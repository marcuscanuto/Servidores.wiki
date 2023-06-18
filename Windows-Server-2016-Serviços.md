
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

![WSM_1]()