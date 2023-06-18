![IIS1](https://github.com/marcuscanuto/Servidores/blob/main/IIS1.png)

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

* Clique no nome do seu servidor para ver as configurações.

* No lado direito da tela, você encontrará as opções de Restart, Start e Stop, que permitem reiniciar, iniciar e parar o serviço, respectivamente.
