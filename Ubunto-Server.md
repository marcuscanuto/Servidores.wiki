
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




