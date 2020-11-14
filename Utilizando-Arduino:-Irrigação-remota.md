# Utilizando Arduíno: Irrigação remota

## Apresentação

Bem vindo ao projeto ao projeto "Utilizando Arduino: Irrigação remota" onde veremos uma das maneiras de utilizar o arduino de forma a melhorar nosso dia-a-dia. Resumidamente, o projeto que desenvolveremos ficara com a responsabilidade de, através de um sensor de umidade de solo, realizar a leitura da terra onde estiver inserido, enviar esse sinal através de uma placa e automaticamente abrir a passagem de água, assim molhando a planta. Como complemento, iremos também avisar quando essa planta for irrigada e de tempos em tempos, notificar o usuário de qual é a umidade relativa da terra em volta de sua planta.

## Materiais necessários

> * NodeMCU esp8266
> * Arduino UNO
> * Sensor de umidade do solo
> * Válvula Solenoide
> * Módulo relé
> * Fonte de energia
> * Bateria de no mínimo 5V
> * Mangueira
> * Jumper Fêmea-Fêmea
> * Jumper Macho-Fêmea
> * 2m de fio
> * Adaptador J4 fêmea
> * Planta

### Descrição

----------Inserir imagem 
**NodeMCU esp8266:** Essa é certamente a “peça” mais importante do nosso projeto, custando cerca de R$ 35,00 no Mercado Livre, ela ficará responsável por receber a voltagem do sensor de umidade e realizar os cálculos, tendo assim a umidade percentual. Ele ficará responsável também por enviar o sinal através de uma conexão wifi e um broker por meio do protocolo MQTT. Além disso ficará responsável por enviar esse sinal para o Arduino, que enviará o sinal para o modulo relé. Nessa parte de acionar o rele, seria possível acionar diretamente do NodeMCU, mas como o rele e de 5V e o NodeMCU é de 3,3V, não seria possível ativar o relé sem o uso de um adaptador. 
 
----------Inserir imagem
Arduino UNO: O Arduino UNO é uma placa barata para ser adquirida, custando em torno de R$ 60,00 nas plataformas online de vendas mais populares em território nacional. Mesmo tendo um baixo poder de processamento, é o ideal para o projeto, por ser uma das mais populares, e consequentemente mais fácil de encontrar, ser mais barata, além de já ser muito conhecida por minha parte. Devido a facilidade de implementação do NodeMCU ao protocolo MQTT me fez deixar o Arduino UNO como secundário, utilizando-o apenas para ativar o relé que ativara a válvula solenoide, motivos já explicados no tópico acima.

----------Inserir imagem
Sensor de umidade e temperatura – Para medir a temperatura, deveremos utilizar um sensor como o da imagem, ele serve tanto como sensor de temperatura como de umidade, se encaixando perfeitamente no projeto proposto, além de ser uma das opções mais baratas que encontrei.

----------Inserir imagem
Válvula solenoide – Custando cerca de R$ 30,00, essa válvula serve para controlar o fluxo de água, sendo acionado sempre que o software julgar necessário.

----------Inserir imagem
Modulo relés - Este módulo atuará abrindo e fechando a válvula solenoide citada acima, recebendo comandos do Arduino UNO para que possa ser feita a passagem de água apenas quando necessário. Optei pela menorzinha por ser mais barata e cumprir muito bem nossas necessidades.

----------Inserir imagem
Fontes de energia – Como seria necessárias duas fontes de energia, utilizei uma bateria externa que já tinha em casa para alimentar o Arduino (lembrando que você pode também adquirir alguma bateria que seja de no mínimo 5V) e uma fonte que adquiri para alimentar a válvula solenoide. 

----------Inserir imagem
Jumper Femea-Femea e Jumper Femea-Macho - Esse será um grande facilitador do nosso projeto, é opcional, porém sua utilização facilita significativamente o nosso trabalho para a montagem. Como já possuem entradas que se encaixam com a imensa maioria das peças que utilizaremos aqui, não precisaremos nos preocupar com solda e temos certeza de que os fios ficarão bem presos

----------Inserir imagem
Adaptador J4 fêmea: Será responsável por receber a energia por parte da fonte e distribui-la de maneira que possamos utilizar em nosso projeto.

Além desses itens, temos outros que certamente você possuirá em sua casa, como a mangueira (fique atento ao encaixe da válvula solenoide) e a planta que será irrigada.

### Como conecta-las



