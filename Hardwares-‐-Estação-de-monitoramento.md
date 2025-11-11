Colocar um diagrama macro com base na doc do Junior.
+ tabela com lista dos dispositivos


FORA DA ESTAÇÃO


> Microfone : sensor para capta os sinais acústico para transformar em elétricos (transdutor)

> Vaisala : Sensor meteorologico (faz medições de chuva, vento, umidade, temperatura, pressão)



DENTRO DA estação

> Sonometro : Leitor de sinal elétrico (convertido pelo microfone), processa os sinais e gera os parametros acusticos.

> Placas NI DAQ 9250 + : Conversor analogico digital, realiza digitalização

> NI USB 9171 : placa responsável por enviar os dados digitalizados via USB  



Os sinais processados pelas placas NI são os dados enviados a cada minuto. - VIA MQTT
Os sinais processados pelo sonometro são os dados enviados para fins de relatórios (2x ao dia) - VIA API



> Modem + antena para habilitar internet 

> Conversor serial USB para integrar o vaisala ao pc industrial pelo hub usb.  