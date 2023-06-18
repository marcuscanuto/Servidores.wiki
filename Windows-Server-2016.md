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

1. Acesse a máquina virtual e selecione "Configurações".  

![S_1](https://github.com/marcuscanuto/Servidores/blob/main/S_1.png)

2. Na janela que irá abrir, selecione a opção "Rede".  

3. Na seção "Conectado a", escolha "Placa em modo bridge" para obter um endereço IP da sua rede real, permitindo a conexão com o servidor posteriormente.  

4. Na seção "Avançado", desmarque "Cabo conectado" para evitar atualizações durante a instalação, agilizando o processo.  

![S_2](https://github.com/marcuscanuto/Servidores/blob/main/S_2.png)

5. Salve as configurações com o click em "OK" e feche a janela de configurações.  

6. Agora, inicie a máquina virtual para inicializar a instalação do sistema operacional. Durante a instalação, evite realizar qualquer outra tarefa no seu computador, pois isso pode diminuir a velocidade do processo.   

![S_3](https://github.com/marcuscanuto/Servidores/blob/main/S_3.png)

Avance com a opção "Next"

![S_4](https://github.com/marcuscanuto/Servidores/blob/main/S_4.png)

Selecione " Install now"

![S_5](https://github.com/marcuscanuto/Servidores/blob/main/S_5.png)

A seguir, vamos escolher a versão do Windows que será a 2016 Standard Evaluation (Desktop Experience). Clique em "Next" para prosseguir.

![S_6](https://github.com/marcuscanuto/Servidores/blob/main/S_6.png) 

Aceite os termos flegando a opção " I accept the license terms" e na sequência prossiga clicando em "Next"

![S_7](https://github.com/marcuscanuto/Servidores/blob/main/S_7.png) 

Iremos selecionar a segunda opção para customizar a instalação.

![S_8](https://github.com/marcuscanuto/Servidores/blob/main/S_8.png) 

Selecione o disco e clique em "Next"

![S_9](https://github.com/marcuscanuto/Servidores/blob/main/S_9.png) 

Aguarde a instalação ser concluída. 

![S_10](https://github.com/marcuscanuto/Servidores/blob/main/S_10.png) 

Após reiniciar, a máquina solicitará as informações para o servidor, incluindo a senha. É altamente recomendável que você escolha uma senha forte, contendo letras maiúsculas, minúsculas e números.

![S_11](https://github.com/marcuscanuto/Servidores/blob/main/S_11.png)

Para acessar o servidor, pressione as teclas Ctrl + Alt + Del. Caso não seja possível, você pode entrar clicando na parte superior esquerda do VirtualBox, selecionando "Entrar", depois "Teclado" e, em seguida, "Inserir Ctrl + Alt + Del".  Agora é só colocar suas credenciais. 

![S_12](https://github.com/marcuscanuto/Servidores/blob/main/S_12.png)


***

# Layout Inicial 

Após a conclusão da instalação do servidor e o Login efetuado, você será redirecionado para esse página. 

![LI_1](https://github.com/marcuscanuto/Servidores/blob/main/LI1.png)

Pressione as teclas `Ctrl + Esc` e pesquise por **Server Manager** ao abrir o aplicativo você verá a seguinte tela.

![LI_2](https://github.com/marcuscanuto/Servidores/blob/main/LI2.png)

No canto superior esquerdo você encontrará o **Local Server **, aqui podemos encontrar informações do servidor.

![LI_3](https://github.com/marcuscanuto/Servidores/blob/main/LI3.png)

Na opção **All Servers** podemos encontrar todos os servidores encontrados.

![LI_4](https://github.com/marcuscanuto/Servidores/blob/main/LI4.png)

Em **File and Storage Services** você encontrará o serviço de compartilhamento de arquivo que já se encontra instalado no servidor, é recomendável **não utilizar ele com a configuração inicial**. 

![LI_5](https://github.com/marcuscanuto/Servidores/blob/main/LI5.png)

No canto superior direito, podemos encontrar o **Manage** (Gerenciar), que é a ferramenta central para adicionar ou remover funções e recursos, adicionar servidores, criar grupos de servidores e gerenciar as propriedades do servidor. Essa interface é extremamente poderosa para administrar e configurar o sistema de forma eficiente.

![LI_6](https://github.com/marcuscanuto/Servidores/blob/main/LI6.png)

Além disso, também encontraremos a seção **Tools** (Ferramentas). Nessa seção, estão localizadas as configurações de todas as funções e recursos adicionados no servidor. Aqui, você terá acesso às ferramentas necessárias para ajustar e personalizar as configurações de maneira adequada, garantindo um gerenciamento eficiente do sistema.

![LI_7](https://github.com/marcuscanuto/Servidores/blob/main/LI7.png)


***


# Atualizar Windows Server

É de extrema importância atualizar o servidor. Manter o Windows atualizado é essencial para evitar vulnerabilidades que possam ser exploradas por invasores. Para realizar a atualização, basta acessar o "Windows Update". Algumas atualizações podem demorar bastante, portanto, é recomendável reservar um tempo dedicado exclusivamente para esse processo. Considere reservar pelo menos um dia para realizar todas as atualizações necessárias. 

> ⚠️ Se você estiver utilizando uma máquina virtual e não houver espaço suficiente alocado, é importante ter cuidado ao realizar atualizações, pois isso pode resultar em corrupção da máquina. Certifique-se de que há espaço de armazenamento adequado disponível antes de prosseguir com as atualizações. É recomendável fazer um backup completo da máquina virtual antes de iniciar o processo de atualização, para garantir a segurança dos seus dados.

* Pressione as teclas `Ctrl + Esc`e pesquise por **Windows Update**. 

![AT_1](https://github.com/marcuscanuto/Servidores/blob/main/AT1.png)

* Ao abrir a janela do Windows Update, você pode seguir em **Check For updates** verificar se há atualizações disponíveis. 

![AT_2](https://github.com/marcuscanuto/Servidores/blob/main/AT2.png)

Faça as atualizações.

![AT_3](https://github.com/marcuscanuto/Servidores/blob/main/AT3.png)

**Depois de atualizar o servidor precisa ser reiniciado.**


***"OK"

# Configurações iniciais para Windows Server 2016

## Alterando nome do servidor

Para alterar o nome do servidor faça os seguintes passos:

* Entre em Local Server 
* Clique no nome do servidor em **Computer name**

![CFW_1](https://github.com/marcuscanuto/Servidores/blob/main/CFW2.png)

* Clique em **Change**

![CFW_2](https://github.com/marcuscanuto/Servidores/blob/main/CFW1.png)

* Adicione o nome do seu servidor. É importante que você escolha um nome de fácil identificação do servidor em questão.
* Confirme com o click em **"OK"** e reinicie clicando em **"Restart Now"** novamente.

## Configurando hora do servidor

Agora vamos acertar a hora do servidor, apesar de não parecer importânte acertar a hora do servidor ela é de muita importância, pois todos os logs do sistema ficam registrado as horas isso afeta diretamente os registros de eventos e auditoria, e caso essas horas estejam erradas o servidor pode aprensentar erros de sincronização de eventos, além seus logs estaram todos com as horas erradas dificultando a resolução do problema, para que tais problemas não ocorra vamos arrumar a hora indo em Time Zone.


* Em local server  Acesse o **Time Zone**

![hora1](https://github.com/marcuscanuto/Servidores/blob/main/Hora1.png)

* Clique em **Change Time Zone**

![hora2](https://github.com/marcuscanuto/Servidores/blob/main/Hora2.png)

* Por favor, selecione o fuso horário correspondente a região do seu servidor e clique em OK para confirmar.

![hora3](https://github.com/marcuscanuto/Servidores/blob/main/Hora3.png)


## Configurar IP do Windows Server

Para configurar o endereço IP basta seguir os seguintes passos:

* Acesse Local Server e clique em Ethernet

![IP1](https://github.com/marcuscanuto/Servidores/blob/main/IP1.png)

* Clique com o botão direito do mouse encima da sua placa de rede e depois escolha a opção em Properties.

![IP2](https://github.com/marcuscanuto/Servidores/blob/main/IP2.png)

* Procure a opção de IPV4 e dê dois cliques para abrir a tela de configuração de IP.

![IP3](https://github.com/marcuscanuto/Servidores/blob/main/IP3.png)

* Com a tela de configuração aberta Selecione a opção **"Use the following IP Address"** para colocar o endereço IP do servidor manualmente.
* Se você tiver dúvidas sobre endereçamento IP, você pode acessar o  [LINK](https://www.kaspersky.com.br/resource-center/definitions/what-is-an-ip-address) a seguir para obter mais informações e esclarecimentos adicionais.

* Clique em "**OK"** para confirmar. 

![IP4](https://github.com/marcuscanuto/Servidores/blob/main/IP4.png)

* Selecione "Yes" quando aparecer essa janela.

![IP5](https://github.com/marcuscanuto/Servidores/blob/main/IP5.png)

Após finalizar as configurações iniciais podemos instalar os recursos.

***
![](https://github.com/marcuscanuto/Servidores/blob/main/legal-okay.gif)

