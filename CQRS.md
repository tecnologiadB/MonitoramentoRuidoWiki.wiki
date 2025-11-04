# Padrão CQRS (Command Query Responsibility Segregation)

## 1. Conceito

O padrão **CQRS (Command Query Responsibility Segregation)** propõe a **separação das responsabilidades** de **escrita (Command)** e **leitura (Query)** em um sistema.

Em um modelo tradicional, a mesma classe ou serviço lida com operações de leitura e escrita sobre a mesma base de dados.  
No CQRS, essas operações são divididas, permitindo **modelos e fluxos otimizados para cada tipo de operação**.

| Tipo de Operação | Responsabilidade | Efeito no Estado |
|------------------|------------------|------------------|
| **Command** | Altera o estado do sistema | Sim |
| **Query** | Lê o estado do sistema | Não |

---

## 2. Motivação

Em sistemas de grande porte, é comum que a carga de **leitura** e **escrita** seja desbalanceada.  
Muitas vezes, há milhares de consultas para cada operação de gravação.

Ao separar essas responsabilidades:
- É possível **escalar leitura e escrita de forma independente**;
- Os **modelos de dados** podem ser otimizados de maneira diferente;
- As consultas podem ser **denormalizadas e simplificadas**;
- O modelo de escrita mantém as **regras de negócio e consistência transacional**.

---

## 3. Arquitetura conceitual

```
                           ┌────────────────────────────┐
                           │        Aplicação           │
                           │      (API / Frontend)      │
                           └────────────┬───────────────┘
                                        │
                    ┌───────────────────┼───────────────────┐
                    │                                       │
             Consultas (Query)                       Comandos (Command)
                    │                                       │
                    ▼                                       ▼
         ┌────────────────────┐                ┌──────────────────────────┐
         │   Read Database    │◄───Eventos─────│   Write Database (ORM)   │
         │ (Projeções/View)   │                │ (Entidades e Domínio)    │
         └────────────────────┘                └──────────────────────────┘
```

**Fluxo resumido:**
1. Um *command* executa uma ação (ex.: criar pedido).
2. O *Command Handler* aplica regras de negócio e grava no banco de escrita.
3. O sistema publica um evento de domínio (ex.: `PedidoCriado`).
4. Um serviço de projeção consome o evento e atualiza o banco de leitura.
5. As consultas subsequentes leem apenas do banco de leitura.

---

## 4. Sincronismo entre as bases (Write → Read)

O sincronismo entre o banco de escrita e o banco de leitura ocorre de forma **assíncrona** através de eventos.

**Etapas do sincronismo:**
1. O `CommandHandler` grava os dados no banco de escrita.
2. Um evento é publicado na **Outbox** (ou fila/mensageria).
3. O **Projection Handler** consome o evento e atualiza o banco de leitura.
4. O modelo de leitura é então utilizado por APIs e relatórios.

**Observação:** o modelo de leitura é **eventualmente consistente**, ou seja, pode haver um pequeno atraso entre a gravação e a leitura do dado atualizado.

---

## 5. Exemplo de Implementação (C#)

### 5.1. Command e Handler

```csharp
// Command
public record CriarPedidoCommand(Guid ClienteId, decimal ValorTotal);

// Entidade de domínio
public class Pedido
{
    public Guid Id { get; private set; }
    public Guid ClienteId { get; private set; }
    public decimal ValorTotal { get; private set; }
    public DateTime DataCriacao { get; private set; }

    private Pedido() { }

    public static Pedido Criar(Guid clienteId, decimal valorTotal)
    {
        if (valorTotal <= 0)
            throw new ArgumentException("Valor total inválido.");

        return new Pedido
        {
            Id = Guid.NewGuid(),
            ClienteId = clienteId,
            ValorTotal = valorTotal,
            DataCriacao = DateTime.UtcNow
        };
    }
}
```

```csharp
// Command Handler
public class CriarPedidoHandler : IRequestHandler<CriarPedidoCommand>
{
    private readonly IUnitOfWork _uow;
    private readonly IOutbox _outbox;

    public CriarPedidoHandler(IUnitOfWork uow, IOutbox outbox)
    {
        _uow = uow;
        _outbox = outbox;
    }

    public async Task Handle(CriarPedidoCommand command, CancellationToken ct)
    {
        var pedido = Pedido.Criar(command.ClienteId, command.ValorTotal);
        await _uow.Pedidos.AddAsync(pedido, ct);
        await _uow.CommitAsync(ct);

        await _outbox.AddAsync(new PedidoCriadoEvent(pedido.Id, pedido.ClienteId, pedido.ValorTotal), ct);
    }
}
```

---

### 5.2. Evento e Projeção

```csharp
// Evento de domínio
public record PedidoCriadoEvent(Guid PedidoId, Guid ClienteId, decimal ValorTotal);

// Projeção (atualiza o modelo de leitura)
public class PedidoProjectionHandler : INotificationHandler<PedidoCriadoEvent>
{
    private readonly IReadDbContext _readDb;

    public PedidoProjectionHandler(IReadDbContext readDb)
    {
        _readDb = readDb;
    }

    public async Task Handle(PedidoCriadoEvent notification, CancellationToken ct)
    {
        var view = new PedidoView
        {
            Id = notification.PedidoId,
            ClienteId = notification.ClienteId,
            ValorTotal = notification.ValorTotal,
            Status = "Criado"
        };

        await _readDb.PedidosView.UpsertAsync(view, ct);
    }
}
```

---

### 5.3. Query Handler

```csharp
public record ObterPedidoQuery(Guid PedidoId);

public class ObterPedidoHandler : IRequestHandler<ObterPedidoQuery, PedidoView?>
{
    private readonly IReadDbContext _readDb;

    public ObterPedidoHandler(IReadDbContext readDb)
    {
        _readDb = readDb;
    }

    public async Task<PedidoView?> Handle(ObterPedidoQuery query, CancellationToken ct)
    {
        return await _readDb.PedidosView.FindAsync(query.PedidoId, ct);
    }
}
```

---

## 6. Benefícios

- Escalabilidade independente de leitura e escrita.  
- Melhor performance para consultas complexas.  
- Isolamento de responsabilidade entre regras de negócio e relatórios.  
- Facilidade de auditoria com eventos de domínio.  
- Flexibilidade tecnológica: bancos diferentes podem ser usados para leitura e escrita.

---

## 7. Desafios

- Maior complexidade arquitetural.  
- Consistência eventual: leitura pode ficar momentaneamente desatualizada.  
- Infraestrutura adicional: mensageria, outbox, projeções e monitoração.  
- Manutenção de projeções: é necessário gerenciar reprocessamentos e replays.

---

## 8. Padrões complementares

| Padrão | Objetivo |
|--------|-----------|
| Outbox Pattern | Garantir publicação de eventos após escrita bem-sucedida |
| Event Sourcing | Persistir eventos em vez de estados (opcional) |
| Saga Pattern | Coordenar transações distribuídas entre contextos |
| Idempotência | Evitar duplicação ao reprocessar eventos |
| Retry e Circuit Breaker | Resiliência entre serviços de sincronismo |

---

## 9. Boas práticas

- Commands e Queries devem ser imutáveis e sem efeitos colaterais inesperados.  
- Handlers devem ser pequenos e específicos.  
- Projeções devem ser idempotentes.  
- O modelo de leitura pode ser reconstruído a partir dos eventos.  
- Monitorar atraso de sincronismo entre Write DB e Read DB.  
- Evitar duplicação de lógica entre os dois lados.

---

## 10. Conclusão

O CQRS é um padrão indicado quando:
- O sistema possui grande volume de leitura e regras complexas de escrita;
- Há necessidade de escalabilidade independente;
- O domínio exige clareza de responsabilidade e eventual consistência aceitável.

Em aplicações simples, o uso pode ser excessivo.  
Mas em sistemas corporativos e de missão crítica, o CQRS proporciona alta performance, manutenção previsível e separação de preocupações bem definida.

---

**Referências recomendadas:**
- Greg Young — CQRS Documents  
- Vaughn Vernon — Implementing Domain-Driven Design  
- Microsoft Docs — CQRS Pattern (Cloud Design Patterns)  
- Udi Dahan — Commands, Events and Responsibilities
