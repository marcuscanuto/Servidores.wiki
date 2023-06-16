![ws_1]()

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

.Iso Windows Server 2016

O processo de download do arquivo .iso é bastante fácil, bastando visitar  [o website oficial de downloads](https://www.microsoft.com/pt-br/evalcenter/download-windows-server-2016) e selecionar a opção de **64 bits** em Inglês. Utilizaremos nessa wiki a versão 

> ⚠️ A versão que utilizaremos nessa wiki destina-se exclusivamente a testes, com uma duração gratuita de 180 dias. Caso você deseje implementá-la como um servidor de produção, é altamente recomendado adquirir uma licença oficial para garantir seu funcionamento contínuo e adequado.

![ws_2]()


***

# Máquina virtual e instalação do sistema operacional.

Para criar a máquina virtual, entre no VirtualBox e selecione a opção "Novo".

![VB_1]()

Em seguida, escolha um nome para identificar o seu servidor Windows e selecione também a imagem ISO correspondente ao sistema operacional. Clique em "Próximo".

![VB_2]()

Agora vamos ajustar as configurações de hardware da nossa máquina virtual. Essa etapa é altamente dependente do seu hardware específico. É recomendado utilizar menos de 50% da capacidade do seu computador, tanto em termos de CPU 

![VB_3]()

⚠️ A recomendação é colocar no mínimo 30GB

![VB_4]()

Em seguida, você será apresentado a um resumo das configurações realizadas. Nesse momento, é importante revisar todas as configurações feitas anteriormente e, caso esteja tudo correto, clique em "Finalizar".

![VB_5]()


***

# Sistema operacional 










 
