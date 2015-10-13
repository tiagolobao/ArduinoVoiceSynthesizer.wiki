Welcome to the ArduinoVoiceSynthesizer wiki!
Bem vindo ao Arduino Voice Synthesizer wiki!

### Objetivo/Justificativa
O Sintetizador de voz com Arduino surgiu de uma atividade do PET Elétrica UFBA chamada Assistividade, que tem como objetivo a criação de tecnologias assistivas, realizando um produto final.

### Algoritimo
O algoritimo utilizado tem como base regras de português para separação silábica/fonética. Ele é capaz de separar com hífens a palavra digitada pelo usuário. Após a separação, as sílabas são reproduzidas uma a uma pelo arduino, utilizando o banco de sílabas previamente gravados por um dos desenvolvedores. Há alguns ajustes pós separação que foram feitos para ajustar os fonemas, como por exemplo o caso da letra 'C', que pode possuir som tanto de 'S' quanto de 'K'.

### Listagem das sílabas
A lista foi feita a partir de todas as combinações possíveis que formam fonemas sendo elas úteis ou não. 

### Bugs, Erros e etc
1. O amplificador não funciona muito bem pois ele não da muita potência ao som.
2. Ainda não diferencia silabas tônicas, acentuação e etc.
3. Um SD card formatado como FAT não permite um número grande de arquivos armazenados no root. Talvez tenha fazer uma modificação na biblioteca do SimpleSDAudio para acessar uma diretório diferente.
4. A Maioria das palavras de origem estrangeira não possuem suporte para a separaçaõ, já que não se incluem em algumas normas da gramática e algumas como "Pizza" São consideradas como especiais e possuem uma gravação só pra elas.
5. A letra 'X' não possui regra para os fonemas, ou seja, cada caso é um caso, portanto algumas palavras com 'X' não serão pronunciadas corretamente.

