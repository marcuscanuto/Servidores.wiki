``
![imagem de servidor](https://github.com/marcuscanuto/Servidores/blob/main/servidor.jpg)

# INTRODUÇÃO

Este wiki detalha todas as etapas necessárias para implementar um servidor Linux, conforme proposto pelo docente [Paulo Henrique Sousa Barbosa](https://github.com/agenteph) na disciplina de Redes de Computadores II, do curso de Ciência da Computação do IFMA - Campus Imperatriz. O projeto foi executado pelo discente Marcus Vinicius Canuto Silva e o processo utiliza uma máquina virtual, tornando-o similar a um computador real após a execução de um pen-drive bootável. Caso seja necessário, fornecemos links úteis para auxiliar na criação do pen-drive bootável e instalação do VirtualBox.

> 1 -[Criar pendrive bootável](https://tecnoblog.net/responde/como-criar-um-pendrive-bootavel-com-uma-distro-do-linux/)

> 2 - [Boot no pendrive](https://tecnoblog.net/responde/boot-pen-drive-windows-mac/)

> 3 - [Como instalar o virtualBox](https://blog.b2bstack.com.br/virtualbox/)

# Especificações do computador

Processador: Intel(R) Core(TM) i5-10300H CPU @ 2.50GHz   2.50 GHz  
Memória ram: 8GB  
Placa de vídeo: GTX 1650  
Sistema operacional: Windows 11 home   
Disco: SSD  
Placa de rede: Gigabit  

# .Iso Ubunto Server

O processo de download do arquivo .iso é bastante fácil, bastando visitar o website oficial de downloads https://ubuntu.com/download/server e selecionar a opção "Download Ubuntu Server". Eu optei por utilizar a versão Ubuntu Server 22.04.2 LTS.


![Download Iso ubunto server](https://github.com/marcuscanuto/Servidores/blob/main/ISO.png)


#  VirtualBox 


Com o arquivo .iso em mãos, crie uma nova máquina virtual no VirtualBox clicando em "ferramentas" e logo em seguida em "Novo" na parte superior. 

![Maquina virtual](https://github.com/marcuscanuto/Servidores/blob/main/VirtualBOX.png)


Agora devemos escolher o nome da máquina virtual, logo em seguida selecionar na opção "tipo" e na opção "versão" modelos compatíveis com a sua .Iso. Feito a configuração selecione a opção "próximo" para avançar. 

![nome maquina virtual](https://github.com/marcuscanuto/Servidores/blob/main/VirtualBOX2.png)

A próxima etapa consiste em configurar o hardware da máquina virtual, levando em consideração as especificações do seu computador. É recomendável utilizar no máximo metade da capacidade da CPU e da memória RAM disponíveis. Após realizar as configurações, basta avançar para a próxima etapa clicando em "próximo".

![Definindo memória](https://github.com/marcuscanuto/Servidores/blob/main/Definindo%20memoria.png)


1 - É importante selecionar um espaço em disco que atenda às necessidades da sua máquina virtual.  
2 - **Certifique-se de que você não selecione menos de 10GB para disco rígido**, já que esse espaço pode não ser suficiente.  
3 - Você pode selecionar mais ou menos espaço dependendo da capacidade do seu disco rígido.  
4 - Selecione "próximo"

![Definindo memória de disco](https://github.com/marcuscanuto/Servidores/blob/main/Definindo%20memoria2.png)

Verifique as configurações agora para garantir que tudo esteja corretamente configurado e logo em seguida confirme em "finalizar".

![VirtualBox concluindo a configuracao](https://github.com/marcuscanuto/Servidores/blob/main/ConclusaoDaVB.png)

# Adicionando a .Iso no virtualBox

Vamos adicionar a.Iso ao seu sistema virtual. Para fazer isso, siga estes passos:  

1 - Primeiro, selecione a opção "Configurações"  
![Instalando SO](https://github.com/marcuscanuto/Servidores/blob/main/Instalando_SO_1.png)

2 - Em seguida, clique em "Armazenamento" e vá para a opção "Controladora de IDE" e selecione "Vazio". Em seguida, clique na imagem do disco azul em "Drive Óptico" e selecione a imagem de disco que você deseja adicionar ao sistema.
![adicionando a ISO](https://github.com/marcuscanuto/Servidores/blob/main/Adicionando_a_ISO.png).

3 -  Com a .Iso selecionada confirme no "ok"
![Instalando SO3](https://github.com/marcuscanuto/Servidores/blob/main/Instalando_SO_3.png)
.

# Instalando sistema operacional - Ubunto Server

Antes de começarmos, vamos desativar a conexão de rede durante a instalação para acelerar o processo, já que, caso contrário, haveria múltiplos downloads durante a instalação. Para realizar esse procedimento, é necessário acessar as **configurações**.

![Instalando SO](https://github.com/marcuscanuto/Servidores/blob/main/Instalando_SO_1.png)

Em seguida, clique em "Rede" e na janela de configurações de rede, escolha a opção "Placa em modo bridge" na seção "Conectado a". Essa opção fará com que o computador virtual adquira o endereço IP da sua rede real, permitindo a conexão ao servidor. Além disso, na seção "Avançado", desmarque a opção "Cabo conectado" para que não haja downloads de pacotes durante a instalação, o que pode causar atrasos e tornar o processo mais lento. Clique em "ok" para continuar. 

![Instalando SO](https://github.com/marcuscanuto/Servidores/blob/main/Instalando_SO_2.png)

Para iniciar o servidor virtual, clique na opção que apresenta o símbolo de uma seta verde. Essa opção é responsável por iniciar o servidor virtual e colocá-lo em funcionamento.

![Instalando SO](https://github.com/marcuscanuto/Servidores/blob/main/Instalando_SO_1.png)

Após ligar a máquina virtual, a tela inicial será exibida e você deverá escolher a opção "Try or Install Ubuntu Server" para prosseguir com a instalação.

![Instalando SO4](https://github.com/marcuscanuto/Servidores/blob/main/Instalando_SO_4.png)

Você agora deverá selecionar o seu idioma e confirmar com a tecla Enter do seu telcado. 

![Instalando SO5](https://github.com/marcuscanuto/Servidores/blob/main/Instalando_SO_5.png)

Aqui deverá ser selecionado o idioma do teclado.

![Instalando SO6](https://github.com/marcuscanuto/Servidores/blob/main/Instalando_SO_6.png)

Nesta etapa, é necessário escolher o tipo de instalação desejada. Recomenda-se selecionar a opção "Ubuntu server (minimized)" para instalar a versão mais simplificada do sistema e, em seguida, clicar em "Concluído". 

![Instalando SO7](https://github.com/marcuscanuto/Servidores/blob/main/Instalando_SO_7.png)

Esta seção apresenta as opções de entrada da rede. Caso você queira desativá-la, basta selecionar a opção "Continuar sem rede". Isso permitirá que você continue utilizando o sistema sem a conexão com a rede. Em outras palavras, se você optar por não conectar-se à rede, poderá prosseguir utilizando o sistema normalmente.

![Instalando SO8](https://github.com/marcuscanuto/Servidores/blob/main/Instalando_SO_8.png)

basta selecionar a opção "Concluído". Em outras palavras, é possível ignorar essa etapa, já que não há necessidade de configurar um proxy neste momento.

![Instalando SO9](https://github.com/marcuscanuto/Servidores/blob/main/Instalando_SO_9.png)

Pressione "Concluído" aqui

![Instalando SO10](https://github.com/marcuscanuto/Servidores/blob/main/Instalando_SO_10.png)

Pressione "Concluído" aqui

![Instalando SO11](https://github.com/marcuscanuto/Servidores/blob/main/Instalando_SO_11.png)

Aqui é apresentado um resumo das configurações, pressione o botão "Concluído" para finalizar o processo.

![Instalando SO12](https://github.com/marcuscanuto/Servidores/blob/main/Instalando_SO_12.png)

Este é um aviso importante: ao prosseguir, você estará confirmando uma alteração de configuração e não será possível voltar atrás. Por favor, esteja ciente de que, após clicar em "Continuar", suas configurações serão atualizadas e não poderão ser restauradas às anteriores. 

![Instalando SO13](https://github.com/marcuscanuto/Servidores/blob/main/Instalando_SO_13.png)

Na próxima etapa, será preciso digitar os dados de acesso, incluindo o nome do servidor e do usuário, juntamente com a senha do servidor. É fundamental não esquecer do nome de usuário e da senha, pois serão necessários para efetuar o login. Depois de preencher os campos com precisão, é só selecionar a opção "Concluído".

![Instalando SO14](https://github.com/marcuscanuto/Servidores/blob/main/Instalando_SO_14.png)

Você pode optar por não atualizar para o Ubuntu Pro e continuar clicando em "Continuar".

![Instalando SO15](https://github.com/marcuscanuto/Servidores/blob/main/Instalando_SO_15.png)

Você está sendo perguntado se deseja instalar o SSH agora, mas é possível prosseguir sem instalá-lo, pois o serviço será instalado posteriormente. Clique em "Concluído".

![Instalando SO16](https://github.com/marcuscanuto/Servidores/blob/main/Instalando_SO_16.png)

Nesta etapa, ocorrerá a instalação do sistema operacional e, se for bem-sucedida, basta clicar em "Reboot Now" para reiniciar o servidor.

![Instalando SO17](https://github.com/marcuscanuto/Servidores/blob/main/Instalando_SO_17.png)

Após a reinicialização do servidor, você será direcionado para uma tela de login, onde deverá inserir suas informações de autenticação, como nome de usuário e senha. Ao inserir as credenciais previamente criadas, você poderá acessar o sistema novamente.

![Instalando SO18](https://github.com/marcuscanuto/Servidores/blob/main/Instalando_SO_18.png)

Assumindo que todas as etapas tenham sido realizadas corretamente, você terá acesso ao servidor.

![Instalando SO19](https://github.com/marcuscanuto/Servidores/blob/main/Instalando_SO_19.png)

# Pacotes

Para manter nossos pacotes atualizados, é importante seguir o seguintes passo.

> 1 -Selecione a opção "Cabo Conectado" na caixa de configurações de rede da máquina virtual. Dessa forma, será possível utilizar a conexão de internet no computador virtual.

![Instalando SO20](https://github.com/marcuscanuto/Servidores/blob/main/Instalando_SO_20.png)

> 2 - Devemos está sempre em modo Root a partir de agora. Para acessar o modo Root digite o comando `sudo su` e confirme com sua senha.

![Instalando SO21](https://github.com/marcuscanuto/Servidores/blob/main/Instalando_SO_21.png)

> 3 - Para atualizar os pacotes em seu sistema, você pode utilizar o comando "apt update" para atualizar a lista de pacotes disponíveis e em seguida utilizar o comando "apt upgrade" para baixar e atualizar os pacotes instalados em seu sistema operacional. É importante manter seus pacotes atualizados para garantir a segurança e o bom desempenho de seu sistema. Certifique-se de que você possui permissões de administrador para executar esses comandos e tenha em mente que pode ser necessário reiniciar seu sistema após a atualização para que as mudanças tenham efeito. `apt update && apt upgrade`

![Atualizar pacotes](https://github.com/marcuscanuto/Servidores/blob/main/Instalando_SO_21.png) 


# Utilitários para o Ubunto Server


Nesta etapa do processo de instalação, iremos proceder com a instalação de diversos utilitários que serão utilizados durante a instalação do servidor. Para alcançar esse objetivo, será necessário executar o código `sudo apt install nano inetutils-ping net-tools iptables iptraf-ng man-db openssh-server zip`

![utilitarios1](https://github.com/marcuscanuto/Servidores/blob/main/Utilit%C3%A1rios.png)

![utilitarios2](https://github.com/marcuscanuto/Servidores/blob/main/Utilit%C3%A1rios2.png)

Os pacotes que serão instalados são: 

**Nano:** O Nano é um editor de texto baseado em terminal popular e versátil para Linux. 

**inetutils-ping:** É uma ferramenta de linha de comando que testa a conectividade da rede enviando pacotes de dados para um endereço IP e medindo a latência e a taxa de perda de pacotes. É útil para diagnosticar problemas de rede e verificar a conectividade entre dispositivos em uma rede local.

**Net-tools:** É um conjunto de ferramentas de rede que oferece um conjunto de comandos de linha de comando que permitem visualizar informações importantes da rede, como endereços IP, rotas e conexões abertas. Entre os comandos mais conhecidos estão o ifconfig, que permite visualizar e configurar as interfaces de rede, o route, que exibe e edita a tabela de roteamento, e o netstat, que mostra estatísticas de rede e informações de conexões ativas. Essas ferramentas são úteis para diagnosticar problemas de rede, monitorar a atividade da rede e configurar as interfaces de rede.

**iptables:** É uma ferramenta de linha de comando que oferece recursos para gerenciamento de firewall em sistemas Linux. Ele permite bloquear ou permitir o tráfego de rede com base em regras definidas pelo usuário, utilizando um conjunto de filtros que podem ser aplicados às conexões de entrada, saída e encaminhadas por um determinado dispositivo. Com o iptables, os administradores de sistemas podem criar regras de firewall que limitam ou controlam o acesso a serviços específicos, como SSH, HTTP ou FTP, além de proteger a rede contra ataques maliciosos. A ferramenta oferece uma ampla gama de opções para personalizar as regras de firewall e garantir a segurança da rede.

**iptraf-ng:** É uma ferramenta de monitoramento de rede com interface gráfica que exibe informações em tempo real sobre o tráfego de rede. É usado para identificar gargalos e problemas de desempenho na rede.

**man-db:** É um sistema de gerenciamento de manuais de usuário do Linux que fornece acesso rápido a informações detalhadas sobre comandos e programas do sistema, ajudando os usuários a aprender e usar o sistema operacional. É uma ferramenta essencial para administradores de sistemas e usuários avançados.

**OpenSSH-server:** É um servidor SSH que permite acesso remoto seguro a servidores Linux. Ele criptografa a conexão entre o cliente e o servidor, garantindo a segurança da comunicação. É amplamente usado na administração de sistemas Linux em ambientes corporativos ou em nuvem.

**Zip:** uma ferramenta para compactar arquivos no formato ZIP. Ele permite criar, extrair e manipular arquivos compactados.