![ws_1](https://github.com/marcuscanuto/Servidores/blob/main/WS_1.png)

# Introdução

Este wiki detalha todas as etapas necessárias para implementar um servidor Linux, conforme proposto pelo docente [Paulo Henrique Sousa Barbosa](https://github.com/agenteph) na disciplina de Redes de Computadores II, do curso de Ciência da Computação do IFMA - Campus Imperatriz. O projeto foi executado pelo discente Marcus Vinicius Canuto Silva e o processo utiliza uma máquina virtual, tornando-o similar a um computador real após a execução de um pen-drive bootável. Caso seja necessário, fornecemos links úteis para auxiliar na criação do pen-drive bootável e instalação do VirtualBox.

> 1 -[Criar pendrive bootável](https://tecnoblog.net/responde/como-criar-um-pendrive-bootavel-com-uma-distro-do-linux/)

> 2 - [Boot no pendrive](https://tecnoblog.net/responde/boot-pen-drive-windows-mac/)

> 3 - [Como instalar o virtualBox](https://blog.b2bstack.com.br/virtualbox/)

***

# Especificações do computador

Processador: Intel(R) Core(TM) i5-10300H CPU @ 2.50GHz 2.50 GHz  
Memória ram: 8GB  
Placa de vídeo: GTX 1650  
Sistema operacional: Windows 11 home  
Disco: SSD  
Placa de rede: Gigabit  


***

# .Iso Windows Server 2016

O processo de download do arquivo .iso é bastante fácil, bastando visitar  [o website oficial de downloads](https://www.microsoft.com/pt-br/evalcenter/download-windows-server-2016) e selecionar a opção de **64 bits** em Inglês. Utilizaremos nessa wiki a versão 

> ⚠️ A versão que utilizaremos nessa wiki destina-se exclusivamente a testes, com uma duração gratuita de 180 dias. Caso você deseje implementá-la como um servidor de produção, é altamente recomendado adquirir uma licença oficial para garantir seu funcionamento contínuo e adequado.

![ws_2](https://github.com/marcuscanuto/Servidores/blob/main/WS_2.png)


***

# Máquina virtual.

Para criar a máquina virtual, entre no VirtualBox e selecione a opção "Novo".

![VB_1](https://github.com/marcuscanuto/Servidores/blob/main/VB_1.png)

Em seguida, escolha um nome para identificar o seu servidor Windows e selecione também a imagem ISO correspondente ao sistema operacional. Clique em "Próximo".

![VB_2](https://github.com/marcuscanuto/Servidores/blob/main/VB_2.png)

Agora vamos ajustar as configurações de hardware da nossa máquina virtual. Essa etapa é altamente dependente do seu hardware específico. É recomendado utilizar menos de 50% da capacidade do seu computador, tanto em termos de CPU 

![VB_3](https://github.com/marcuscanuto/Servidores/blob/main/VB_3.png)

⚠️ A recomendação é colocar no mínimo 30GB

![VB_4](https://github.com/marcuscanuto/Servidores/blob/main/VB_4.png)

Em seguida, você será apresentado a um resumo das configurações realizadas. Nesse momento, é importante revisar todas as configurações feitas anteriormente e, caso esteja tudo correto, clique em "Finalizar".

![VB_5](https://github.com/marcuscanuto/Servidores/blob/main/VB_5.png)


***

# Sistema operacional 

Para tornar o processo de instalação mais rápido e configurar a rede para uma conexão adequada, siga estes passos:

1. Acesse as configurações da máquina virtual.  

![S_1](https://github.com/marcuscanuto/Servidores/blob/main/VB_1.png)

2. Na seção de configurações de rede, desative a conexão de rede ou desconecte a interface de rede.  

![S_2]()

3. Na mesma janela, selecione a opção "Rede".  

![S_3]()

4. Na seção "Conectado a", escolha "Placa em modo bridge" para obter um endereço IP da sua rede real, permitindo a conexão com o servidor posteriormente.  

![S_4]()

5. Na seção "Avançado", desmarque "Cabo conectado" para evitar atualizações durante a instalação, agilizando o processo.  

![S_5]()

6. Salve as configurações e feche a janela de configurações.  

7. Agora, inicie a instalação do sistema operacional na máquina virtual.  
8. Durante a instalação, evite realizar qualquer outra tarefa no seu computador, pois isso pode diminuir a velocidade do processo.  









 
