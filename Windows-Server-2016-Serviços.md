
# IIS e FTP -  Internet Information Services & File Transfer Protocol.

IIS é um servidor web da Microsoft projetado para hospedar sites e aplicativos na plataforma Windows Server. Ele fornece uma infraestrutura robusta para o processamento de solicitações HTTP e HTTPS, permitindo a entrega de conteúdo na web de forma rápida e eficiente. 

FTP é um protocolo de rede utilizado para transferir arquivos entre um cliente e um servidor. No Windows Server, o suporte ao FTP é fornecido pelo Internet Information Services (IIS), que inclui um serviço de FTP nativo.

Para instalar faça os seguintes passos:

* Vá para o Manage Server e clique em **Manage**. 
* Clique em **Add Roles and Features**.
* Clique em **"NEXT"**. 
* Em Installation Type vamos selecionar a primeira opção(Role-based or feature-based installation).
* Selecione o servidor que deseja instalar o serviço. 
* Flag a opção **Web Server (IIS)** e clique em **"Next"**
* Pressione **"Next" ** novamente pois não iremos selecionar nenhuma Features.
* Ao abrir o resume pode seguir com o **"Next"**.


![IIS2](https://github.com/marcuscanuto/Servidores/blob/main/IIS2.gif)


* Na seção "Roles Services" é onde faremos a seleção dos recursos que serão instalados. No GIF a seguir, você poderá visualizar todos os recursos selecionados para esta wiki. Em seguida, pressione o botão "Next" para prosseguir. Não esquece de flegar o FTP e **clique em "Next".**    

* Após a seleção dos recursos na seção "Roles Services", o próximo passo é exibido o resumo da instalação. Antes de prosseguir, é recomendado exportar a configuração para gerar um relatório que pode ser utilizado para auditorias de sistema no futuro. Essa medida visa garantir um registro das configurações e servir como referência para análises e revisões posteriores. Exportar a configuração é uma prática importante para manter um histórico documentado e facilitar eventuais verificações de conformidade.

* Clique em **Export Configuration Settings**

* Escolha a pasta para salvar seu arquivo. Recomenda-se a pasta Documents e clique em **"SAVE"**.

* Clique em **"Install"**

* Quando tudo for instalado clique em close.

* Para testar digite o seu endereço IP no navegador.
 
![IIS3](https://github.com/marcuscanuto/Servidores/blob/main/IIS3.gif)


***


# Configurando o IIS e FTP


Para acessar as configurações basta seguir os seguintes passo:

* Acesse Tools e procure por **Internet Information Services (IIS) Manager**

* **Clique no nome do seu servidor** para ver as configurações.

* No lado direito da tela, você encontrará as opções de **Restart, Start e Stop**, que permitem reiniciar, iniciar e parar o serviço, respectivamente.

* Ao clicar no botão direito do mouse em cima do nome do servidor você encontrará as opções de **Add site e Add FTP**

* Na categoria "Sites", você encontrará a opção "Default Web Site". Ao clicar nessa opção, você poderá acessar as configurações relacionadas ao site padrão. Em seguida, clique duas vezes em "Default Document" para visualizar os documentos padrões do site.

* Para encontrar a pasta onde ficam os arquivos padrão do site no Windows Server, você pode seguir o caminho `C:/inetpub/wwwroot`.

* Na categoria "Sites", ao selecionar o **"Default Web Site"** e em seguida dar um duplo clique em **"Authentication"**, você terá acesso às configurações de autenticação. Nessa seção, é possível habilitar ou desabilitar os métodos de autenticação disponíveis, como autenticação básica, autenticação integrada do Windows, autenticação de formulário, entre outros.

![IIS4](https://github.com/marcuscanuto/Servidores/blob/main/IIS4.gif)

Para adicionar um site siga os passos:

* Clique com o botão direito do mouse no nome do seu servidor e escolha a opção Add site.

* Escolha o nome do seu site

* Crie uma nova pasta nesse caminho `C:/inetpub/wwwroot`, iremos utilizar o http e a porta 8080.

* Finalize clicando em **"OK"**.

![IIS5](https://github.com/marcuscanuto/Servidores/blob/main/IIS5.gif)

* Para criar o arquivo index.html e ser exibido o site sigo os passos:

* Entre na pasta `C:/inetpub/wwwroot` copie o arquivo **iistart** e cole dentro da pasta do seu novo site.

* Renomeie o arquivo para **index** e abra o arquivo com o bloco de notas.

* Personalize o HTML como quiser.

* Para realizar modificações nas páginas de erro, você pode acessar a categoria "Sites" e clicar em **"Error pages"**. Nessa seção, você terá a opção de visualizar a localização dos arquivos ou substituí-los por arquivos personalizados de sua escolha.

![IIS6](https://github.com/marcuscanuto/Servidores/blob/main/IIS6.gif)


Para liberar a porta 8080 no Firewall siga os passos:

* Pesquise na barra de pesquisa por "Firewall" e selecione o **"Windows firewall with Advanced Security"**.

* Na parte superior esquerda você encontrará o "Inbound Rules" ao entrar selecione a opção **"New rule"**.

* Selecione a opção **"Port"** e pressione "Next".

* Selecione a **porta 8080** e pressione "Next".

* Selecione a opção **Allow the connection** e pressione "Next".

* Deixe todos os campos marcados e pressione "Next".

* Coloque **o nome do site**(SiteTeste) e pressione "Finish".

* Para realizar o teste abra no navegador com o endereço IP/8080 ou endereço IP/sua porta.

![IIS7.1](https://github.com/marcuscanuto/Servidores/blob/main/IIS7.1.png)

![IIS7](https://github.com/marcuscanuto/Servidores/blob/main/IIS7.gif)
 
Para criar um certificado SSL auto assinado basta seguir os seguintes passos:

* Clique no nome do servidor para aparecer as opções e logo em seguida clique em **"Server Certificates"**.

* Clique agora em "Create self-Signed certificate" 

* Escolha o nome para o seu certificado.

* Em **"Select a certificate store for the new certificate"** selecione a opção **"Web hosting"**. Pressione "OK"****

![IIS8](https://github.com/marcuscanuto/Servidores/blob/main/IIS8.gif)

Para adicionar o certificado ao site criado siga os passos:

* Clique no site com o botão direito e escolha a opção "Edit Bindings...".

* Clique em **"Add"** 

* Em "type" selecione **"https"** 

* Em "SSL certificate:" **Selecione o seu certificado gerado** e na sequência clique me "OK" e "close"

* Como o certificado não foi autenticado por nenhuma certificadora o navegador considera perigoso.

![IIS9.1](https://github.com/marcuscanuto/Servidores/blob/main/IIS9.1.png)

![IIS9](https://github.com/marcuscanuto/Servidores/blob/main/IIS9.gif)

Dentro da seção "Address and Domain Restrictions", é possível gerenciar as restrições de acesso com base em endereços IP ou domínios. Siga as etapas:

* Para adicionar uma restrição de IP vá até as opções de configurações do site e selecione **"IP Address and Doma..."**

* "Add Allow Entry" permite o IP.

* "Add deny Entry" nega acesso ao IP .

![IIS10](https://github.com/marcuscanuto/Servidores/blob/main/IIS10.gif)


***

# Samba 

O Samba é um software de código aberto que implementa o protocolo de compartilhamento de arquivos do Windows, permitindo que um servidor com sistema operacional Windows Server atue como um servidor de arquivos e impressão compatível com clientes Windows.

## Instalação Samba

Para seguir com a instalação siga o passo a passo:

![WSM_1](https://github.com/marcuscanuto/Servidores/blob/main/WSM_1.gif)

* EM **"File Server Resouce Manager"** é onde faremos as configurações.


![WSM_2](https://github.com/marcuscanuto/Servidores/blob/main/WSM_2.gif)

* Dentro da seção **"Quotas Management"** e, mais especificamente, na opção "Quotas", você pode definir limites para o uso de recursos de uma determinada pasta. Isso inclui a capacidade de estabelecer um limite máximo de espaço em disco que a pasta pode ocupar, limitando a quantidade de megabytes (MB) que podem ser armazenados na pasta.

* Dentro da seção **"Quota Templates"**, você tem a opção de utilizar configurações pré-definidas que podem ser aplicadas facilmente em suas pastas compartilhadas.

* Dentro da seção **"File Screens Management"** e, mais especificamente, na opção "File Screens", você pode configurar regras para controlar os tipos de arquivos que são permitidos ou bloqueados em uma determinada pasta compartilhada.

* Dentro da seção **"File Screens Templates"**, você tem a opção de utilizar configurações pré-definidas que podem ser facilmente aplicadas em suas pastas compartilhadas. Esses templates são conjuntos de configurações pré-configuradas que agilizam o processo de implementação de restrições de arquivos.

* Na seção **"File Management Tasks"**, você pode visualizar todas as atividades em andamento no momento. No entanto, se não houver nenhuma atividade em curso no seu servidor no momento, a lista estará vazia.  

* Dentro da seção **"Reports Storage Management"**, você pode configurar os relatórios que o servidor irá gerar sobre todas as atividades ocorrendo no sistema. Esses relatórios são de extrema importância para fins de auditoria, pois fornecem um registro detalhado dos eventos e ações que acontecem no servidor. Permite escolher o local de armazenamento, 

![WSM_3](https://github.com/marcuscanuto/Servidores/blob/main/WSM_3.gif)

> Vamos criar uma pasta compartilhada. 

* Acesse **"File and Storage Services"** e, em seguida, vá para a seção **"Shares"**.

* No espaço em branco clique com o botão direito do mouse e selecione **"New shere"**.

* Na sequência selecione **"SMB Shere - Advanced"**.

* Selecionar **"Type a custom path"** para selecionarmos uma pasta personalizada e logo após clique em **"Browser"**.

* Vamos criar uma pasta para ser compartilhada e na sequência selecione **"Select Folder"**.

* Selecione "NEXT".

* Coloque uma descrição para a pasta caso necessário e prossiga .

* Na próxima etapa iremos flegar os 3 itens. Em seguida você verá as informações para cada item.

> **"Enable Access-based Enumeration"** é uma opção que controla a visibilidade de arquivos e pastas compartilhados com base nas permissões dos usuários. Ao habilitá-la, somente os itens acessíveis pelos usuários serão visíveis, garantindo maior segurança e evitando informações desnecessárias.

> **"Allow caching of share"** permite o armazenamento em cache dos arquivos compartilhados nos clientes, visando melhorar o desempenho e a velocidade de acesso.

> **"Encrypt Data Access"** criptografa dados em um compartilhamento de pasta, protegendo a confidencialidade durante a transmissão pela rede.

* Na próxima clique em **"Customize Permissions".**

* Ao abrir a janela clique em **"Disable Inheritance"** e na sequência em **"Remove all inherited permissions from this object"** para apagar as permissões predefinidas.

* Agora clique em **"Add"**, na sequência clique **"Select a principal"**  e em seguida em **"Advanced"**.

* Clique em **"Find Now", selecione o usuário e clique em "OK".**

* Agora selecione as permissões do usuário e clique em "OK".

* Prossiga com "Next".

* Na sequência, você pode escolher as quotas desejadas ou selecionar um template e avançar.

* Mostrará o resumo e podemos selecionar **"Create"**.

* Em "Shares" podemos ver nossa pasta compartilhada.

![WSM_4](https://github.com/marcuscanuto/Servidores/blob/main/WSM_4.gif)


***

# DHCP

O DHCP (Dynamic Host Configuration Protocol) é um serviço no Windows Server que permite a configuração automática e distribuição de endereços IP e outras configurações de rede para dispositivos em uma rede local. Ele simplifica o processo de configuração de redes, atribuindo dinamicamente endereços IP aos dispositivos conectados.

## Instalando o DHCP

Siga os passos a seguir:

![WDH_1](https://github.com/marcuscanuto/Servidores/blob/main/WDH_1.gif)

## Configurando DHCP

*  Acesse **"Tools"** e em seguida **"DHCP"**.

* Clique com o botão direito do mouse em cima de **"IPV4"** e selecione a opção **"New Scope"**.

* Ao abrir a tela escolha o nome da configuração e faça a descrição.

* Defina a faixa de IP. Para obter informações sobre como configurar um endereço IP, consulte o seguinte [LINK](https://www.hardware.com.br/tutoriais/endereco-ip-cidr/). Após preencher as informações pressione o "Next".

* A próxima etapa é destinada à exclusão de uma faixa de IP. No entanto, nesta wiki específica, não iremos realizar nenhuma exclusão de faixa de IP. Pressione **"Next"**.

* A próxima etapa define o quanto tempo uma máquina irá permanecer com um IP. Podemos definir com 1 dia e pressionar "Next". 

* Defina o Getway. Nessa wiki vamos definir o servidor como como getway.

* A próxima etapa é definir o DNS.

* Pressione **"Next"** na próxima etapa.

* Pressione **"Finish"**.

![WDH_2](https://github.com/marcuscanuto/Servidores/blob/main/WDH_2.gif)

* Indo na seção **"Reservation"** e clicando com o botão direito e selecioando a opção "New Reservation" podemos reservar um endereço IP.

* Ao clicar com o botão direito em **"IPV4"** e selecionar a opção **"Reconcile All Scope"** e em seguida selecionar **"Verify"** poderá ver se toda a configuração está ok.

* Ao clicar com o botão direito em **"IPV4"** e selecionar a opção **"Properties"** podemos definir as atualizações das estatísticas a cada 10h.

* Ao clicar com o botão direito em **"IPV4"** e selecionar a opção **"Display statistcs"** podemos verificar as estatísticas.

![WDH_3](https://github.com/marcuscanuto/Servidores/blob/main/WDH_3.gif)


***


# Serviço de impressão e documento.

Print and Document Services são serviços relacionados à impressão e documentação oferecidos por empresas ou departamentos internos. Eles incluem atividades como impressão, digitalização, gerenciamento de documentos, encadernação e acabamento, e serviços de envio e entrega. Esses serviços são úteis para empresas, instituições de ensino e escritórios governamentais, pois ajudam a otimizar o fluxo de trabalho, melhorar a organização e reduzir custos operacionais.


## Instalando impressora.

Siga os passos:

![WIMP1](https://github.com/marcuscanuto/Servidores/blob/main/WIMP1.gif)

## Configurando a impressora.

Siga os passos:

* Acesse **"Tools"** e me seguida em **"Print Management"**.

* Em um Print Server, existem pastas importantes para o gerenciamento das impressoras:

> Pasta **"Drivers"**: Armazena os drivers das impressoras suportadas pelo servidor.

> Pasta **"Forms":** Guarda as formas de papel disponíveis para impressão.

> Pasta **"Ports":** Contém informações sobre as portas de comunicação das impressoras.

> Pasta **"Printers":** Lista todas as impressoras disponíveis no servidor.

* Clique com o botão direito do mouse no servidor de impressão desejado. No menu de contexto, selecione a opção **"Properties"**.

* Clique no botão **"Add Port"** (Adicionar Porta). Isso abrirá uma nova janela onde você pode selecionar o tipo de porta a ser adicionada.

* Na nova janela, selecione a opção **"Standard TCP/IP Port"** (Porta TCP/IP Padrão) e clique em **"New Port"** (Nova Porta).

* Na nova janela, insira o endereço IP da impressora na seção **"Printer Name or IP Address"** (Nome da Impressora ou Endereço IP). Certifique-se de inserir o endereço IP correto da impressora à qual você deseja adicionar a porta.

* Clique em **"Next"** e em seguida em **"Finish".**


![WIMP2](https://github.com/marcuscanuto/Servidores/blob/main/WIMP2.gif)

* Para adicionar um drive acesse a aba **"drivers"** e em seguida clique em **"Add..."**.

* Clique em **"Next".**

* Escolha entre 32 bits ou 64 bits.

* Ao adicionar uma nova porta TCP/IP no Print Server, você pode escolher o driver para instalar. O servidor já possui vários drivers pré-instalados para diferentes modelos de impressoras. Basta selecionar o driver correspondente ao modelo da impressora que será conectada à porta TCP/IP. Certifique-se de escolher o driver correto para garantir a compatibilidade e o funcionamento adequado da impressora.

* Pressione **"Next"** e em seguida em **"Finish".**


*  Ao acessar a página web em `127.0.0.1/printers/` no Print Server, você pode verificar se o servidor está funcionando corretamente. No entanto, se você ainda não instalou nenhuma impressora, a página estará vazia, pois não há impressoras listadas. Após instalar uma impressora no servidor, a página exibirá as impressoras instaladas, mostrando seu nome, status e opções de gerenciamento.

![WIMP3](https://github.com/marcuscanuto/Servidores/blob/main/WIMP3.gif)


* Para adicionar uma impressora clique com o botão direito em cima do **"Printers"** e selecione a opção **"Add Printer".**

* Selecione a opção **"Add a new printer using an existing port"** para adicionar a impressora na porta existente.

*  Clique  em **"Install a New Driver"** para instalar um novo drive para impressora.

* Escolha o Driver.

* Escolha o nome de identificação para a impressora.

* Clique em **"Finish".**

* Podemos ver a impressora cadastrada em `127.0.0.1/printers/`

* Clicando nela temos mais detalhes.

* Na seção **"Properties"** iremos encontrar informações sobre a impressora.

![WIMP4](https://github.com/marcuscanuto/Servidores/blob/main/WIMP4.gif)



***

# Active Directory

O Active Directory (AD) é um serviço de diretório da Microsoft usado para gerenciar recursos de rede em ambientes empresariais. Ele organiza objetos de rede em uma estrutura hierárquica de domínios e fornece autenticação centralizada, autorização e políticas de segurança. O AD facilita a administração de usuários, grupos, computadores e permite a implantação de software e configurações em massa. É uma parte essencial da infraestrutura de rede, oferecendo recursos robustos de gerenciamento e segurança.

## Instalando o Active Directory

Basta seguir os passos:

* No **"Gerenciador do Servidor"**, adicione o serviço "Active Directory Domain Services" marcando a opção correspondente, assim como fizemos anteriormente com outros serviços. Avance com **"Next"**.

![ActiveD1](https://github.com/marcuscanuto/Servidores/blob/main/ActiveD1.png)

* Na seção "features" marque a opção "Group Policy Management". Avance com **"Next".**  

![ActiveD2](https://github.com/marcuscanuto/Servidores/blob/main/ActiveD2.png)


*  Conclua a instalação  clicando em **"Finish".** Quando a instalação for concluída clique em **" Promote this server a domain controller".** Você poderá acessar a opção também clicando na bandeira ao lado da opção "manage".

![ActiveD3](https://github.com/marcuscanuto/Servidores/blob/main/ActiveD3.png)

![ActiveD4](https://github.com/marcuscanuto/Servidores/blob/main/ActiveD4.png)


* No "Gerenciador do Servidor", escolha a opção **"Add a new forest"** (Adicionar uma nova floresta). Em seguida, digite o nome do domínio que você deseja usar. No seu caso, o exemplo é "canuto.local"


![ActiveD5](https://github.com/marcuscanuto/Servidores/blob/main/ActiveD5.png)

* Ao definir o "Forest functional level", é recomendado selecionar uma versão anterior do servidor para garantir compatibilidade com os computadores que irão se conectar. Já no "Domain functional level", opte pela versão atual do servidor. Certifique-se de marcar a opção para instalar o servidor de DNS. Em seguida, crie uma senha de administrador forte. Isso proporcionará maior segurança ao sistema.


![ActiveD6](https://github.com/marcuscanuto/Servidores/blob/main/ActiveD6.png) 


* Avance com o "Next" até aparecer a opção para colocar a NetBios do servidor. 

* No processo de configuração do servidor, avance pressionando "Next" até encontrar a opção para inserir o nome NetBIOS. O nome NetBIOS costuma ser derivado do primeiro nome do domínio. Por exemplo, se o domínio for "canuto.local", o nome NetBIOS será "canuto".

![ActiveD7](https://github.com/marcuscanuto/Servidores/blob/main/ActiveD7.png)

* Avance até instalar o Active directory e a máquina será reiniciada. Podemos ver o nosso domínio funcionando e pronto para configuração. 

![ActiveD8](https://github.com/marcuscanuto/Servidores/blob/main/ActiveD8.png)


## Configurando o Active Directory


* Clique em "Tools" e em seguida em **"DNS" para ter acesso as configurações do DNS e ver as configurações pré-definidas.** 


* Para criar uma nova configuração de DNS basta clicar com o botão direito do mouse e escolher as opções **"New Host"** e **"New Alias".** 

* Ao clicar em "New Host", você terá acesso a uma janela na qual é possível adicionar hosts personalizados. Essa configuração é extremamente útil quando você deseja impedir o acesso a um determinado site. Basta inserir o endereço IP correspondente para redirecionar os usuários para uma página de sua escolha. 

![ActiveD9](https://github.com/marcuscanuto/Servidores/blob/main/ActiveD9.gif)


* Para criar um usuário siga os passos:

* Crie uma organização e adicione o usuário com as informações e selecione a opção para o usuário mudar a senha no primeiro Login.

* Quando o usuário for criado, você pode clicar com o botão direito e ir na opção "Properties" e verá todas as informações do usuário podendo edita-las. 

* Podemos mudar as permissões do usuário em "Member Of".

![ActiveD10](https://github.com/marcuscanuto/Servidores/blob/main/ActiveD10.gif) 



