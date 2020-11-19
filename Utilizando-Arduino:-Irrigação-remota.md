# Utilizando Arduíno: Irrigação remota

### Link para vídeo no Youtube: https://youtu.be/sz-PNVuNwcM

## Apresentação

Bem vindo ao projeto ao projeto "Utilizando Arduino: Irrigação remota" onde veremos uma das maneiras de utilizar o arduino de forma a melhorar nosso dia-a-dia. Resumidamente, o projeto que desenvolveremos ficara com a responsabilidade de, através de um sensor de umidade de solo, realizar a leitura da terra onde estiver inserido, enviar esse sinal através de uma placa e automaticamente abrir a passagem de água, assim molhando a planta. Como complemento, iremos também avisar quando essa planta for irrigada e de tempos em tempos, notificar o usuário de qual é a umidade relativa da terra em volta de sua planta.
![Imagem projeto](https://github.com/Aguilon/ProjetoIOT-irrigacaoRemota/blob/main/projeto_final.jpeg)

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

### Descrição dos itens que serão utilizados

![node](https://github.com/Aguilon/ProjetoIOT-irrigacaoRemota/blob/main/node.png)

**NodeMCU esp8266:** Essa é certamente a “peça” mais importante do nosso projeto, custando cerca de R$ 35,00 no Mercado Livre, ela ficará responsável por receber a voltagem do sensor de umidade e realizar os cálculos, tendo assim a umidade percentual. Ele ficará responsável também por enviar o sinal através de uma conexão wifi e um broker por meio do protocolo MQTT. Além disso ficará responsável por enviar esse sinal para o Arduino, que enviará o sinal para o modulo relé. Nessa parte de acionar o rele, seria possível acionar diretamente do NodeMCU, mas como o rele e de 5V e o NodeMCU é de 3,3V, não seria possível ativar o relé sem o uso de um adaptador. 
 
![arduino](https://github.com/Aguilon/ProjetoIOT-irrigacaoRemota/blob/main/uno.png)

**Arduino UNO:** O Arduino UNO é uma placa barata para ser adquirida, custando em torno de R$ 60,00 nas plataformas online de vendas mais populares em território nacional. Mesmo tendo um baixo poder de processamento, é o ideal para o projeto, por ser uma das mais populares, e consequentemente mais fácil de encontrar, ser mais barata, além de já ser muito conhecida por minha parte. Devido a facilidade de implementação do NodeMCU ao protocolo MQTT me fez deixar o Arduino UNO como secundário, utilizando-o apenas para ativar o relé que ativara a válvula solenoide, motivos já explicados no tópico acima.

![Sensor de umidade](https://github.com/Aguilon/ProjetoIOT-irrigacaoRemota/blob/main/senso.png)

**Sensor de umidade e temperatura –** Para medir a temperatura, deveremos utilizar um sensor como o da imagem, ele serve tanto como sensor de temperatura como de umidade, se encaixando perfeitamente no projeto proposto, além de ser uma das opções mais baratas que encontrei.

![Válvula Solenoide](https://github.com/Aguilon/ProjetoIOT-irrigacaoRemota/blob/main/image.png)

**Válvula solenoide –** Custando cerca de R$ 30,00, essa válvula serve para controlar o fluxo de água, sendo acionado sempre que o software julgar necessário.

![Modulo rele 5V](https://github.com/Aguilon/ProjetoIOT-irrigacaoRemota/blob/main/rele.png)

**Modulo rele -** Este módulo atuará abrindo e fechando a válvula solenoide citada acima, recebendo comandos do Arduino UNO para que possa ser feita a passagem de água apenas quando necessário. Optei pela menorzinha por ser mais barata e cumprir muito bem nossas necessidades.

![fonte energia](https://github.com/Aguilon/ProjetoIOT-irrigacaoRemota/blob/main/fonte.jpg)

**Fontes de energia –** Como seria necessárias duas fontes de energia, utilizei uma bateria externa que já tinha em casa para alimentar o Arduino (lembrando que você pode também adquirir alguma bateria que seja de no mínimo 5V) e uma fonte que adquiri para alimentar a válvula solenoide. 

![jumper](https://github.com/Aguilon/ProjetoIOT-irrigacaoRemota/blob/main/jumper.jpg)

**Jumper Femea-Femea e Jumper Femea-Macho -** Esse será um grande facilitador do nosso projeto, é opcional, porém sua utilização facilita significativamente o nosso trabalho para a montagem. Como já possuem entradas que se encaixam com a imensa maioria das peças que utilizaremos aqui, não precisaremos nos preocupar com solda e temos certeza de que os fios ficarão bem presos

![j4 adaptador](https://github.com/Aguilon/ProjetoIOT-irrigacaoRemota/blob/main/j4.jpg)

**Adaptador J4 fêmea:** Será responsável por receber a energia por parte da fonte e distribui-la de maneira que possamos utilizar em nosso projeto.

Além desses itens, temos outros que certamente você possuirá em sua casa, como a mangueira (fique atento ao encaixe da válvula solenoide) e a planta que será irrigada.

***
### Como realizar as ligações
No fim, termos as seguintes ligações:

![Modelo projeto](https://github.com/Aguilon/ProjetoIOT-irrigacaoRemota/blob/main/projeto_william_bb.jpg)

Iniciando pelo NodeMCU, ele deverá estar recebendo energia de 3.3V do Arduino (Muita atenção aqui, jamais conecte esse cabo onde houver uma emissão de 5V, pois isso irá queimar seu NodeMCU) e a entrada GND do NodeMCU deverá estar conectada na entrada de mesmo nome mais próxima do sinal de 3V do Arduino. Uma saída de sinal deverá ser emitida no NodeMCU que chegará até o arduino, aqui representada pela porta A0 em ambas as placas. Também deverá estar conectada a nossa placa o sensor de umidade do solo, que deverá estar ligada a um pino de alimentação e outro GND, o sinal deverá ser enviada ao pino D5, no nosso código que será tratado mais abaixo, iremos detalhar como esse sinal recebido será tratado.

Já no Arduino UNO, será responsável por emitir o sinal de 5V ara o Módulo rele, que ativará a bomba solenoide e permitirá a passagem de agua que molhará nossa planta. Do outro lado do módulo rele, deverá estar conectada da seguinte maneira, recebendo a carga positiva da fonte na parte onde tem a descrição COM (de alimentação) e caso sua válvula solenoide for do tipo normalmente fechada, deverá ser conectada no local que tem a descrição NO e ir até uma das conexões da válvula. Já a outra entrada, deverá receber o sinal negativo diretamente da fonte. Assim temos o seguinte esquema saindo da fonte: O sinal positivo deverá estar ligado a porta COM do módulo rele, e o sinal negativo deverá estar diretamente conectado a nossa válvula solenoide, exatamente igual ao esquema mostrado acima.

Fique atento a esta ultima parte, caso opte por um módulo rele de 3V, a utilização do Arduino UNO se torna dispensável, já que nesse esquema ativar o rele será sua única função, então você poderá conectar diretamente no NodeMCU e mudar apenas algumas coisinhas no código que será passado. Ao inves de emitir um sinal qualquer para o Arduino, nesse local você deverá enviar a voltagem recebida pelo sensor onde o sensor de umidade estiver alocado, e já realizar a fórmula para conversão e esse sinal se tornar a umidade relativa do solo, logo após, deveremos enviar esse valor pelo nosso tópico no MQTT (será tratado mais a frente).


***
### Códigos

*_Os códigos completos estão disponíveis nos seguintes links_*
* [Código que deverá ser inserido no NodeMCU](https://github.com/Aguilon/ProjetoIOT-irrigacaoRemota/blob/main/sketch_copia.ino)
* [Código que deverá ser inserido no Arduino UNO](https://github.com/Aguilon/ProjetoIOT-irrigacaoRemota/blob/main/sketch_nov07b.ino)

Iremos começar a detalhar o nosso código pela configuração da conexão WIFI, pois precisaremos para conectar nossa placa a internet. Nessa primeira parte, deveremos conectar o NodeMCU a internet, e para isso, ele precisa do nome da rede e a senha, e o broker, que utilizaremos para definir nossa conexão ao MQTT futuramente.

`const char* ssid = "nome_rede"; const char* password = "senha"; const char* mqtt_server = "broker.mqtt-dashboard.com";`

Nesta segunda parte, iremos definir quais pinos desejaremos utilizar, nesse caso iremos iniciar a conexão com o servidor e declarar o pino D5 como output, pois ele ficará responsável por enviar o sinal para o Arduino UNO quando precisar ativar a nossa válvula. 

![Parte 2 do codigo](https://github.com/Aguilon/ProjetoIOT-irrigacaoRemota/blob/main/codigo_01.png) 

Nessa terceira parte do código, iremos ler o valor recebido pelo pino que está alocado na variável "sensor", definido na parte do código anterior, e realizar os cálculos necessários para obtermos a umidade relativa do ar, esse resultado será armazenado na variável "Umidade". Em seguida, temos uma verificação, onde se o valor recebido pelo sensor dor maior que 600, entrará no primeiro IF, esse local deduz que a planta está com pouca umidade e que será necessário ativar a válvula. Assim, definimos o pino que está alocado na variável "valvula" como e fosse HIGH, liberando assim um sinal para o Arduino e, além disso, envia uma mensagem contendo um valor qualquer para o tópico MQTT "oicAguilon/molhado", que terá uma função interessante quando entrarmos na parte do MQTT. 

Caso o valor recebido pelo pino seja menor que 600, isso significa que não será necessário tomar nenhuma ação, então apenas definimos o pino "valvula" como LOW, apenas para garantir que ele não passe nenhuma corrente.

![Parte 3 do codigo](https://github.com/Aguilon/ProjetoIOT-irrigacaoRemota/blob/main/codigo_02.png) 

Essa parte final do Loop, será responsável apenas por esperar de tempos em tempos uma mensagem para o tópico MQTT "oicAguilon/umidade", que também será tratado um pouco mais pra frente.

![Parte 4 do codigo](https://github.com/Aguilon/ProjetoIOT-irrigacaoRemota/blob/main/codigo_03.png) 

Agora iremos para o código do Arduino UNO, que por ter bem menos funções, será relativamente mais simples.

Nessa primeira parte, apenas selecionaremos a pino 8 com output, sendo responsável por enviar o sinal de 5V para o modulo rele, ativando a bomba, e o pino A0 como entrada, recebendo o sinal do NodeMCU.

![Parte 1 do código Arduino](https://github.com/Aguilon/ProjetoIOT-irrigacaoRemota/blob/main/codigo_04.png) 

No LOOP, realizaremos a leitura do pino A0, que apenas conterá algum sinal caso seja enviado pelo NodeMCU, caso haja algum sinal maior que 200, a bomba será aberta por 1 segundo. Caso não haja nenhuma leitura, nada será feito.

![Parte 2 do código Arduino](https://github.com/Aguilon/ProjetoIOT-irrigacaoRemota/blob/main/codigo_04.png) 


***
### Protocolo MQTT

Agora chegamos em uma parte bem interessante, graças a conexão a internet e ao broker configurado mais acima, agora será possível enviar notificações via protocolo MQTT. Como podemos ver no código, temos dois tópicos diferentes, o "oicAguilon/molhado" que será responsável por emitir um alerta sempre que a válvula solenoide for ativada, e o tópico "oicAguilon/umidade", sendo esse responsável por enviar periodicamente a umidade que consta na planta.

Para iniciar a comunicação, você deverá instalar o Node-RED, disponível no link abaixo: 

[Instalar Node-RED](https://nodered.org/)

Após instalado, você deverá ir no prompt de comando e digitar: Node-RED. Em seguida, no seu navegador abra o seguinte link: "http://localhost:1880/" e você terá acesso a página de criação dos comandos.

No final do projeto você deverá ter uma tela similar a esta:

![Final console](https://github.com/Aguilon/ProjetoIOT-irrigacaoRemota/blob/main/Console_node_red.png)

De inicio, você deverá escolher dois nós do tipo "MQTT IN" e configura-los da seguinte maneira:

![servidor](https://github.com/Aguilon/ProjetoIOT-irrigacaoRemota/blob/main/configura%C3%A7%C3%A3o%20servidor.png)

O seu servidor deverá ser configurando contendo seu broker, e cada um dos criados deverá ter o tópico selecionado no código, no nosso caso temos dois: "oicAguilon/molhado" e "oicAguilon/umidade". Depois deveremos conectar um nó do tipo Json para poder converter o Json recebido em String.

Já o nó "function", será responsável por pegar os valores recebidos e formatar a mensagem da maneira que queremos enviar no e-mail do usuário. Deveremos seguir o exemplo do primeiro nó:

![Função converter texto](https://github.com/Aguilon/ProjetoIOT-irrigacaoRemota/blob/main/Funcao_01.png)

Por fim, teremos o grande responsável por comunicar o destinatário por e-mail. Esse nó é bem complicado, primeiro você terá que ir nas configurações do seu e-mail e verificar se é possível receber mensagens do tipo SMTP. Em seguida, você deverá preencher os espaços em branco com seu e-mail, a porta padrão e seu login. 

![no_email](https://github.com/Aguilon/ProjetoIOT-irrigacaoRemota/blob/main/email_SMTP.png)

Agora, as mensagens já chegarão ao nosso e-mail.

![print email](https://github.com/Aguilon/ProjetoIOT-irrigacaoRemota/blob/main/msg.png)

E após todos esses passos, chegamos a conclusão do projeto.