# Internet
## O que é a internet?
A internet é uma rede global de computadores interconectados que utilizam protocolos TCP/IP. As solicitações trafegam por ISPs (Internet Service Provider - Provedor de Serviços de Internet) até servidores DNS (Domain Name Service - Sistema de Nomes de Domínios) para conversão do domínio em um IP e, em seguida, são roteadas pelas redes por meio de roteadores até os servidores de destino. Isso permite uma comunicação global dinâmica e descentralizada.

## Como a internet funciona?
O núcleo da internet é uma rede global de roteadores interconectados, responsáveis ​​por direcionar o tráfego entre diferentes dispositivos e sistemas. Quando você envia dados pela internet, eles são divididos em pequenos pacotes que são enviados do seu dispositivo para um roteador. O roteador examina o pacote e o encaminha para o próximo roteador no caminho em direção ao seu destino. Esse processo continua até que o pacote chegue ao seu destino final.

Para garantir que os pacotes sejam enviados e recebidos corretamente, a internet utiliza uma variedade de protocolos, incluindo o Protocolo de Internet (IP) e o Protocolo de Controle de Transmissão (TCP). O IP é responsável por rotear os pacotes para o destino correto, enquanto o TCP garante que os pacotes sejam transmitidos de forma confiável e na ordem correta.

Além desses protocolos principais, há uma ampla gama de outras tecnologias e protocolos usados ​​para permitir a comunicação e a troca de dados pela internet, incluindo o Sistema de Nomes de Domínio (DNS), o Protocolo de Transferência de Hipertexto (HTTP) e o protocolo Secure Sockets Layer/Transport Layer Security (SSL/TLS). Como desenvolvedor, é importante ter um conhecimento sólido de como essas diferentes tecnologias e protocolos funcionam em conjunto para permitir a comunicação e a troca de dados pela internet.

## Protocolos
Os protocolos desempenham um papel fundamental na viabilização da comunicação e da troca de dados pela internet. Um protocolo é um conjunto de regras e padrões que definem como as informações são trocadas entre dispositivos e sistemas.

Existem muitos protocolos diferentes usados ​​na comunicação pela Internet, incluindo o Protocolo de Internet (IP), o Protocolo de Controle de Transmissão (TCP), o Protocolo de Datagrama do Usuário (UDP), o Sistema de Nomes de Domínio (DNS) e muitos outros.

O IP é responsável por rotear os pacotes de dados para o destino correto, enquanto o TCP e o UDP garantem que os pacotes sejam transmitidos de forma confiável e eficiente. O DNS é usado para traduzir nomes de domínio em endereços IP, e o HTTP é usado para transferir dados entre clientes e servidores.

Um dos principais benefícios do uso de protocolos padronizados é que eles permitem que dispositivos e sistemas de diferentes fabricantes e fornecedores se comuniquem entre si sem problemas. Por exemplo, um navegador desenvolvido por uma empresa pode se comunicar com um servidor web desenvolvido por outra empresa, desde que ambos sigam o protocolo HTTP.

## IP's e DNS
Um endereço IP é um identificador exclusivo atribuído a cada dispositivo em uma rede. Ele é usado para encaminhar dados para o destino correto, garantindo que as informações sejam enviadas ao destinatário pretendido. Endereços IP são normalmente representados como uma série de quatro números separados por pontos, como "192.168.1.1".

Nomes de domínio, por outro lado, são nomes legíveis por humanos usados ​​para identificar sites e outros recursos da internet. Normalmente, são compostos de duas ou mais partes, separadas por pontos. Por exemplo, "google.com" é um nome de domínio. Nomes de domínio são traduzidos em endereços IP usando o Sistema de Nomes de Domínio (DNS).

O DNS é uma parte essencial da infraestrutura da internet, responsável por traduzir nomes de domínio em endereços IP. Quando você insere um nome de domínio no seu navegador, seu computador envia uma consulta DNS a um servidor DNS, que retorna o endereço IP correspondente. Seu computador então usa esse endereço IP para se conectar ao site ou outro recurso que você solicitou.

## Introdução ao HTTP e HTTPS
HTTP (Hypertext Transfer Protocol) e HTTPS (HTTP Secure) são dois dos protocolos mais comumente usados ​​em aplicativos e serviços baseados na Internet.

HTTP é o protocolo usado para transferir dados entre um cliente (como um navegador da web) e um servidor (como um site). Quando você visita um site, seu navegador envia uma solicitação HTTP ao servidor, solicitando a página da web ou outro recurso que você solicitou. O servidor então envia uma resposta HTTP de volta ao cliente, contendo os dados solicitados.

HTTPS é uma versão mais segura do HTTP, que criptografa os dados transmitidos entre o cliente e o servidor usando criptografia SSL/TLS (Secure Sockets Layer/Transport Layer Security). Isso fornece uma camada adicional de segurança, ajudando a proteger informações confidenciais, como credenciais de login, informações de pagamento e outros dados pessoais.

Ao visitar um site que utiliza HTTPS, seu navegador exibirá um ícone de cadeado na barra de endereço, indicando que a conexão é segura. Você também poderá ver as letras "https" no início do endereço do site, em vez de "http".

## Construindo Aplicações com TCP/IP
TCP/IP (Transmission Control Protocol/Internet Protocol) é o protocolo de comunicação subjacente usado pela maioria dos aplicativos e serviços baseados na internet. Ele fornece uma entrega de dados confiável, ordenada e sem erros entre aplicativos executados em diferentes dispositivos.

Ao criar aplicativos com TCP/IP, há alguns conceitos-chave a serem entendidos:

- Portas: As portas são usadas para identificar o aplicativo ou serviço em execução em um dispositivo. Cada aplicativo ou serviço recebe um número de porta exclusivo, permitindo que os dados sejam enviados ao destino correto.
- Sockets: Um socket é uma combinação de um endereço IP e um número de porta, representando um ponto de extremidade específico para comunicação. Sockets são usados ​​para estabelecer conexões entre dispositivos e transferir dados entre aplicativos.
- Conexões: Uma conexão é estabelecida entre dois soquetes quando dois dispositivos desejam se comunicar. Durante o processo de estabelecimento da conexão, os dispositivos negociam vários parâmetros, como o tamanho máximo do segmento e o tamanho da janela, que determinam como os dados serão transmitidos pela conexão.
- Transferência de dados: Uma vez estabelecida a conexão, os dados podem ser transferidos entre os aplicativos em execução em cada dispositivo. Os dados são normalmente transmitidos em segmentos, cada um contendo um número de sequência e outros metadados para garantir uma entrega confiável.

Ao criar aplicativos com TCP/IP, você precisará garantir que seu aplicativo seja projetado para funcionar com as portas, soquetes e conexões apropriados. Você também precisará estar familiarizado com os diversos protocolos e padrões comumente usados ​​com TCP/IP, como HTTP, FTP (File Transfer Protocol) e SMTP (Simple Mail Transfer Protocol). Entender esses conceitos e protocolos é essencial para criar aplicativos e serviços baseados na Internet eficazes, escaláveis ​​e seguros.

## Protegendo a comunicação na Internet com SSL/TLS
Como discutimos anteriormente, SSL/TLS é um protocolo usado para criptografar dados transmitidos pela internet. É comumente usado para fornecer conexões seguras para aplicativos como navegadores, clientes de e-mail e programas de transferência de arquivos.

Ao usar SSL/TLS para proteger a comunicação na Internet, há alguns conceitos importantes a serem entendidos:

- Certificados: Certificados SSL/TLS são usados ​​para estabelecer confiança entre o cliente e o servidor. Eles contêm informações sobre a identidade do servidor e são assinados por uma terceira parte confiável (uma Autoridade Certificadora) para verificar sua autenticidade.
- Handshake: Durante o processo de handshake SSL/TLS, o cliente e o servidor trocam informações para negociar o algoritmo de criptografia e outros parâmetros para a conexão segura.
- Criptografia: Uma vez estabelecida a conexão segura, os dados são criptografados usando o algoritmo acordado e podem ser transmitidos com segurança entre o cliente e o servidor.