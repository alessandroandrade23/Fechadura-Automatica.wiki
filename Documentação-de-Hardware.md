### Módulo WiFi ESP8266 NodeMcu ESP-12


O ESP8266 é um microcontrolador do fabricante chinês Espressif que inclui capacidade de comunicação por Wi-Fi. Com o tempo vários fabricantes criaram módulos e placas de desenvolvimento utilizando o ESP8266. Essas placas variam em tamanho, número de pinos ou tipo de conexão com computador. <br>
Esta pequena placa permite que microcontroladores se conectem a uma rede sem fio fazendo conexões TCP/IP.Este equipamento foi lançado inicialmente com quase nenhuma documentação no idioma Inglês. O sucesso se deu ao fato do custo ser muito barato em relação a outros dispositivos no mercado.

![](https://github.com/alessandroandrade23/Fechadura-Automatica/blob/master/1.png)

![](https://github.com/alessandroandrade23/Fechadura-Automatica/blob/master/2.png)

### Especificações do microcontrolador:

* Módulo NodeMcu Lua ESP-12E
* Versão do módulo: V2
* Tensão de operação:
* Pinos Digitais: 3,3 V
* Pino Analógico: 1,0 V
* Wireless padrão 802.11 b/g/n
* Antena embutida
* Conector micro-usb para programação e alimentação
* Modos de operação: STA/AP/STA+AP
* Suporta 5 conexões TCP/IP
* Portas GPIO: 13
* D0 (GPIO16) só pode ser usado como entrada ou saída, não suporta outras funções (interrupção, PWM, I2C, etc)
* GPIO com funções de PWM, I2C, SPI, etc
* Resolução do PWM: 10 bits (valores de 0 a 1023)
* 01x Conversor analógico digital (ADC)
* Distância entre pinos: 2,54mm
* Dimensões: 49 x 26 x 7 mm (sem considerar os pinos)

### IDE de desenvolvimento
A linguagem oficial do chip ESP8266 é a Lua, porém também pode-se utilizar a linguagem usada em arduino, com isso podemos usar a IDE do arduino.

![](https://github.com/alessandroandrade23/Fechadura-Automatica/blob/master/3.png)

### Módulo de Relé

* Entendendo um Relé
Um relé é semelhante a um interruptor porém sem a necessidade de ativá-lo manualmente, para isso ele tem um sistema engenhoso que quando alimentado, fecha o contato

* Esse sistema engenhoso possui um eletroímã, ou seja. Uma bobina que quando energizada criará um campo eletromagnético, se tornando um imã. Devido a força de atração magnética do eletroímã teremos a movimentação do interruptor. Veja a imagem abaixo para que possa entender melhor:

![](https://github.com/alessandroandrade23/Fechadura-Automatica/blob/master/4.png)

Quando alimentamos os terminais 3 e 4 da bobina, ela gera um campo eletromagnético que atrai a haste conectada ao terminal 2, que vence a força exercida pela mola conectada a ela. Isso faz com que essa haste se mova até encostar na haste conectada ao terminal 1. Com isso, teremos o contato fechado.

Quando paramos de alimentar a bobina através dos terminais 3 e 4, a força magnética exercida sobre a haste conectada ao terminal 2 deixa de existir e a mola puxa a haste de volta ao seu lugar inicial, abrindo o contato. Portanto, agora temos um interruptor acionado por uma bobina.

![](https://github.com/alessandroandrade23/Fechadura-Automatica/blob/master/5.png)

especificações:

* Vcc – Pino para alimentação 5V
* GND – Pino para Terra 0v
* IN – Pino de comando do módulo. Esse é o pino responsável por ligar ou desligar o relé.

### Protoboard

É uma placa com furos e conexões condutoras para montagem de circuitos elétricos experimentais. A grande vantagem de usar essa placa é a possibilidade de montar, desenvolver e testar diversos circuitos eletrônicos, tudo sem ter que soldar os componentes.

![](https://github.com/alessandroandrade23/Fechadura-Automatica/blob/master/6.png)

### Capacitores
Os capacitores são componentes que armazenam energia elétrica. Quando você conecta um capacitor à uma fonte de energia, o capacitor absorve energia até ficar com a mesma tensão desta fonte. Ao retirar a fonte, o capacitor continua carregado e você pode usar esta energia armazenada para alimentar um circuito. 
A diferença de um capacitor para uma bateria é que ele carrega e descarrega muito mais rápido e pode fazer isto muito mais vezes antes de estragar.

![](https://github.com/alessandroandrade23/Fechadura-Automatica/blob/master/7.png)