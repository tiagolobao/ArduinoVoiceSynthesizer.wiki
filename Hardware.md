![Protoboard feita nos testes iniciais](http://i.imgur.com/De6W0b6.jpg)

## Lista de componentes
* 1 x Arduíno (testado no UNO e MEGA)
* 1 X Leitor de cartão SD
* 1 X Mini teclado USB
* 1 X Display LCD
* 1 X Circuito integrado LM386 (Amplificador)
* 1 X Conector USB Fêmea
* 1 X Conector P2 (Cabo de áudio usado para testar)
* Capacitores e Resistores (Olhar site do amplificador, link na página inicial)
* 1 X Auto Falante

## Conexões
* Pinos pré definidos SPI (Serial Peripheral Interface) => Informações no site do arduíno
* Pino configurados na programação CS (Chip Select) => Pino 7
* Pinos configurados na programação para o USB => Pinos 8 e 2 (DataPin e IRQpin Respectivamente)
* Pinos pré definidos para saída de áudio =>  44 Arduíno MEGA e 9 Arduíno UNO
* Pinos configurados na programação para o display LCD => Pinos 0 ,1, 3, 4, 5 e 6 (RS, Enable, D4, D5, D6 e D7 Respectivamente) 

Os pinos configurados na programação podem ser alterados na sketch.