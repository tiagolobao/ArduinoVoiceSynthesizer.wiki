
O código pode ser separado em 3 partes, teclado, separação silábica e reprodução. 

# Bibliotecas

LiquidCrystal -> O display LCD utilizado para mostrar a frase sendo digitada. Já existe documentação de como é utilizado no site do arduino
SimpleSDAudio -> Utilizado para reproduzir os audios. Mais informações: http://www.hackerspace-ffm.de/wiki/index.php?title=SimpleSDAudio
PS2Keyboard -> A biblioteca utilizada para utilizad um teclado usb no arduino (Não funcionou com todos os teclados). Mais informações: http://labdegaragem.com/forum/topics/usando-teclado-usb-no-arduino
PROGMEM -> Utilizado para guardar constantes na memória flash, economizando memória RAM. Indispensável para o funcionamento no arduino UNO. Mais informações no próprio site do arduino.

### PROGMEM
Uma grande quantidade de linhas se resume em constantes guardadas na memória flash (PROGMEM), para definir as substituições que devem ser feitas a partir da função String.replace(String1,String2); Você lendo as variáveis pode entender o porque de cada substituição. Um exemplo: "QU-E" é Substituido por "KE" para ser reproduzida corretamente a palavra "QUEIJO". Em cada linha de if da separação possui uma exemplo de aplicação daquela condição.

### SimpleSDAudio
Existe tudo isso explicando no site mas o materias está em inglês.
Para utilizar essa biblioteca é necessário converter os arquivos de áudio WAV para arquivos de texto AFM. A pasta com o programa que converte está dentro da pasta da biblioteca.
Esse biblioteca gasta 1k de memória RAM.