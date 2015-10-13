Welcome to the ArduinoVoiceSynthesizer wiki!
Bem vindo ao Arduino Voice Synthesizer wiki!

### Objetivo/Justificativa
O Sintetizador de voz com Arduino surgiu de uma atividade do PET Elétrica UFBA chamada Assistividade, que tem como objetivo a criação de tecnologias assistivas, realizando um produto final.

### Algoritimo
O algoritimo utilizado tem como base regras de português para separação silábica/fonética. Ele é capaz de separar com hífens a palavra digitada pelo usuário. Após a separação, as sílabas são reproduzidas uma a uma pelo arduino, utilizando o banco de sílabas previamente gravados por um dos desenvolvedores. Há alguns ajustes pós separação que foram feitos para ajustar os fonemas, como por exemplo o caso da letra 'C', que pode possuir som tanto de 'S' quanto de 'K'.

### Listagem das sílabas
A lista foi feita a partir de todas as combinações possíveis que formam fonemas sendo elas úteis ou não. 

### O código
O código pode ser separado em 3 partes, teclado, separação silábica e reprodução. abaixo segue o uso de cada biblioteca:
* LiquidCrystal -> O display LCD utilizado para mostrar a frase sendo digitada. Já existe documentação de como é utilizado no site do arduino
* SimpleSDAudio -> Utilizado para reproduzir os audios. Mais informações: http://www.hackerspace-ffm.de/wiki/index.php?title=SimpleSDAudio
* PS2Keyboard -> A biblioteca utilizada para utilizad um teclado usb no arduino (Não funcionou com todos os teclados). Mais informações: http://labdegaragem.com/forum/topics/usando-teclado-usb-no-arduino
* PROGMEM -> Utilizado para guardar constantes na memória flash, economizando memória RAM. Indispensável para o funcionamento no arduino UNO. Mais informações no próprio site do arduino.

Uma grande quantidade de linhas se resume em constantes guardadas na memória flash (PROGMEM), para definir as substituições que devem ser feitas a partir da função String.replace(String1,String2); Você lendo as variáveis pode entender o porque de cada substituição. Um exemplo: "QU-E" é Substituido por "KE" para ser reproduzida corretamente a palavra "QUEIJO". Em cada linha de if da separação possui uma exemplo de aplicação daquela condição.



### Bugs, Erros e etc
1. O amplificador não funciona muito bem pois ele não da muita potência ao som.
2. Ainda não diferencia silabas tônicas, acentuação e etc.
3. Um SD card formatado como FAT não permite um número grande de arquivos armazenados no root. Talvez tenha fazer uma modificação na biblioteca do SimpleSDAudio para acessar uma diretório diferente.







