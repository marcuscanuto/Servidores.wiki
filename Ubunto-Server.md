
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


