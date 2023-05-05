![ssh imagem](https://github.com/marcuscanuto/Servidores/blob/main/ssh%20imagem.jpg)

# Serviço SSH

O SSH (Secure Shell) é um protocolo de rede criptografado que permite a conexão segura e remota entre computadores em uma rede. Ele permite que um usuário se conecte a um servidor remotamente, fornecendo um canal seguro para a transmissão de informações. O SSH é comumente usado para acessar servidores Linux ou Unix a partir de um computador local ou de outro servidor remoto. Ele permite que os usuários executem comandos e gerenciem o sistema remoto como se estivessem fisicamente conectados a ele. O SSH é uma ferramenta essencial para a administração remota de servidores e computadores em uma rede.

### Configurando

No Linux, a maioria das configurações são armazenadas em arquivos de texto. Para configurar o serviço SSH, você pode acessar o arquivo de configuração sshd_config, que está localizado em `/etc/ssh/sshd_config.`

Para acessar esse arquivo, abra um terminal e digite o seguinte comando:
`sudo nano /etc/ssh/sshd_config`

![ssh1](https://github.com/marcuscanuto/Servidores/blob/main/SSH1.png)

Isso abrirá o arquivo sshd_config no editor de texto Nano com privilégios de administrador (devido ao comando sudo). A partir daqui, você pode fazer as alterações necessárias no arquivo, como mudar a porta padrão do SSH ou permitir o acesso somente a usuários específicos.

![ssh2_errata](https://github.com/marcuscanuto/Servidores/blob/main/SSH2_errata.png)

![ssh3](https://github.com/marcuscanuto/Servidores/blob/main/SSH3.png)

Após fazer as alterações, salve o arquivo pressionando as teclas Ctrl+O, seguido de Enter, e depois saia do editor de texto pressionando Ctrl+X. Lembre-se de reiniciar o serviço SSH para que as alterações entrem em vigor, digitando o seguinte comando:

`sudo systemctl restart ssh`

Isso deve recarregar as configurações do SSH e permitir que você se conecte ao servidor com as novas configurações.

![ssh4](https://github.com/marcuscanuto/Servidores/blob/main/SSH4.png)

Após reiniciar o serviço SSH com o comando "sudo systemctl restart ssh", você pode verificar se o serviço está sendo executado corretamente usando o comando `sudo systemctl status ssh`

Esse comando mostrará o status atual do serviço SSH e informará se o serviço está em execução ou não. Ele também pode fornecer informações adicionais sobre o status do serviço, como erros ou avisos.

![ssh6](https://github.com/marcuscanuto/Servidores/blob/main/SSH6.png)

![ssh7](https://github.com/marcuscanuto/Servidores/blob/main/SSH7.png)

Está funcionando corretamente.

### Como acessar o SSH.

Para se conectar ao servidor usando o SSH, você precisa conhecer o endereço IP do servidor. Uma maneira de obter o endereço IP do servidor é usando o comando `ifconfig`, que exibe informações sobre as interfaces de rede do sistema. O endereço do servidor é "100.100.201.161".

![ssh8](https://github.com/marcuscanuto/Servidores/blob/main/SSH8.png)

Para se conectar ao servidor via SSH, abra o terminal do seu computador local e digite o seguinte comando: "ssh nome_do_usuário_servidor@endereço_IP_do_servidor -p número_da_porta".

Substitua "nome_do_usuário_servidor" pelo nome de usuário válido do servidor SSH e "endereço_IP_servidor" pelo endereço IP do servidor que você encontrou anteriormente. Também substitua "número_da_porta" pela porta SSH que você configurou no arquivo de configuração do SSH.

Pressione Enter e, em seguida, digite a senha do usuário quando solicitado. Isso iniciará uma conexão SSH segura com o servidor remoto.

Exemplo: ssh ubuntoserver@100.100.210.255 -p 222

Confirme com `yes`

![ssh9](https://github.com/marcuscanuto/Servidores/blob/main/9.png)

`Coloque a senha do servidor`

![ssh10](https://github.com/marcuscanuto/Servidores/blob/main/10.png)

Conexão concluída

![ssh11](https://github.com/marcuscanuto/Servidores/blob/main/11.png)





# 


# Serviço Web - Apache





![apache](https://github.com/marcuscanuto/Servidores/blob/main/APACHE.png)


O serviço Apache é um software de servidor web gratuito e de código aberto que permite a publicação de conteúdo na internet. Ele suporta diversas linguagens de programação, incluindo PHP, Python e Perl, e é altamente configurável, permitindo ajustes para atender às necessidades específicas de cada projeto. O Apache é amplamente utilizado em todo o mundo por empresas, organizações e indivíduos para hospedar sites e aplicativos web, e é considerado um dos servidores web mais confiáveis e seguros disponíveis.

### Como baixar e instalar o apache

Para instalar o Apache, vamos executar o comando `apt install apache2 apache2-doc` como usuário root. Esse comando baixará e instalará o servidor web Apache juntamente com a sua documentação. Certifique-se de estar logado como root antes de executar esse comando.

![apache1](https://github.com/marcuscanuto/Servidores/blob/main/APACHE1.png)

Continue com a opção Y e pressione enter.

![apache2](https://github.com/marcuscanuto/Servidores/blob/main/APACHE2.png)


Após a instalação bem-sucedida do Apache, é possível acessar a página padrão do servidor digitando o IP do seu servidor no navegador. Se tudo estiver configurado corretamente, você verá uma página como a imagem a seguir. Certifique-se de que o IP inserido esteja correto e que o servidor esteja em execução antes de tentar acessar a página

![apache3](https://github.com/marcuscanuto/Servidores/blob/main/APACHE3.jpeg)


### Acessando arquivos de configurações 

**siga os passos a seguir:**

> Digite o comando `cd /etc/apache2` e pressione Enter. Isso levará você para a pasta onde as configurações do Apache estão localizadas.  

![arquivos do apache](https://github.com/marcuscanuto/Servidores/blob/main/arquivosApache.png)

> Para verificar o conteúdo da pasta, digite o comando ls e pressione Enter. Isso irá listar todos os arquivos e pastas presentes na pasta /etc/apache2.  

> Certifique-se de que você tem permissões suficientes para acessar a pasta /etc/apache2. Se você não tiver permissões suficientes, você pode precisar executar o comando com sudo para obter privilégios de administrador.

O Apache é um servidor web amplamente utilizado e suas configurações são definidas em arquivos localizados na pasta /etc/apache2. Aqui está uma descrição mais detalhada dos principais arquivos e pastas de configuração do Apache:

**apache2.conf:** este é o arquivo de configuração principal do Apache e contém as configurações globais do servidor, como o diretório raiz do servidor, os módulos carregados e as opções de log.

**ports.conf:** este arquivo define as portas nas quais o servidor web Apache escuta as conexões. A porta padrão para conexões HTTP é 80, enquanto a porta padrão para conexões HTTPS é 443.

**sites-available e sites-enabled:** estas pastas contêm os arquivos de configuração que definem os sites virtuais que o Apache pode servir. O diretório sites-available contém os arquivos de configuração para todos os sites virtuais disponíveis, enquanto o diretório sites-enabled contém links simbólicos para os arquivos de configuração que estão ativos.

**mods-available e mods-enabled:** estas pastas contêm os arquivos de configuração que definem os módulos do Apache que estão disponíveis e habilitados. O diretório mods-available contém os arquivos de configuração para todos os módulos disponíveis, enquanto o diretório mods-enabled contém links simbólicos para os arquivos de configuração dos módulos habilitados.

**envvars:** este arquivo define as variáveis de ambiente usadas pelo Apache, como o usuário e o grupo sob os quais o servidor é executado.

**conf-available e conf-enabled:** estas pastas contêm arquivos de configuração que são usados para definir opções globais do servidor ou módulos que não têm um arquivo de configuração dedicado. O diretório conf-available contém os arquivos de configuração para todas as opções globais ou módulos disponíveis, enquanto o diretório conf-enabled contém links simbólicos para os arquivos de configuração que estão ativos.

**magic:** este arquivo contém as especificações de formato de arquivo usadas pelo Apache e outros utilitários para determinar o tipo de conteúdo de um arquivo com base em seu conteúdo.



O arquivo de log do Apache é uma ferramenta essencial para monitorar as atividades do servidor e solucionar problemas. Ele registra informações sobre as solicitações que são feitas ao servidor, como o endereço IP do cliente, a data e hora da solicitação, o tipo de solicitação (por exemplo, GET, POST), o recurso solicitado, o código de status da resposta e outros detalhes relevantes. Pode ser acessado no seguinte caminho **/var/log/apache2**

O arquivo de log do Apache pode ser usado para várias finalidades, incluindo:

> 1 - Monitorar o tráfego de rede: o arquivo de log pode ajudar a identificar quantas solicitações foram feitas ao servidor, quais recursos foram solicitados com mais frequência e qual é o padrão de tráfego de rede.

> 2 -Detectar problemas: o arquivo de log pode ajudar a identificar problemas no servidor, como erros de página não encontrada, erros de autenticação, erros de conexão ou outros erros que possam estar ocorrendo.

> 3 - Investigar ataques: o arquivo de log pode ajudar a identificar tentativas de acesso não autorizado ao servidor, como tentativas de login falhadas, solicitações maliciosas ou outros tipos de ataques.

![apache4](https://github.com/marcuscanuto/Servidores/blob/main/APACHE4.png)


### Configurações gerais

Antes de iniciar as configurações, é importante ressaltar algumas práticas recomendadas. Sempre que fizermos uma modificação em um arquivo de configuração, devemos reiniciar o serviço e verificar seu status de funcionamento. Isso evita problemas futuros e torna mais fácil identificar erros caso ocorram.

Agora, podemos começar a configurar o Apache. Vamos entrar no diretório "conf-enabled" e abrir o arquivo "charset.conf".

![apache5](https://github.com/marcuscanuto/Servidores/blob/main/APACHE5.png)

Dentro do arquivo "charset.conf", podemos encontrar a linha "AddDefaultCharset UTF-8" comentada com um "#" no início. Essa configuração faz com que o servidor reconheça caracteres especiais, como letras com acentos, por padrão.

Para ativar essa configuração, basta remover o "#" do início da linha, o que irá descomentar a configuração e habilitar o reconhecimento de caracteres especiais pelo servidor. Agora salve a configuração e reinicie o serviço.

![apache6](https://github.com/marcuscanuto/Servidores/blob/main/APACHE6.png)

![apache7](https://github.com/marcuscanuto/Servidores/blob/main/APACHE7.png)


Para prosseguirmos com a configuração, voltaremos à pasta do Apache e abriremos o arquivo "apache2.conf". Lá, iremos modificar a opção "Timeout", que define o tempo que uma conexão do cliente permanece aberta. É importante lembrar que deixar o tempo muito alto pode consumir recursos do servidor e afetar o desempenho.

Nessa configuração, vamos definir o valor de 60 segundos para o Timeout. Assim, as conexões do cliente serão encerradas automaticamente após um minuto de inatividade, evitando problemas de desempenho e liberando recursos do servidor.

![apache8](https://github.com/marcuscanuto/Servidores/blob/main/APACHE8.png)

![apache9](https://github.com/marcuscanuto/Servidores/blob/main/APACHE9.png)

Para configurar o parâmetro MaxKeepAliveRequests no arquivo apache2.conf, que define a quantidade de solicitações que podem ser enviadas por uma única conexão mantida ativa, ajudando a equilibrar o desempenho e o uso de recursos do servidor, basta localizá-lo no arquivo e definir um valor para ele. No caso, você pode definir o valor como 50, como exemplo.

![apache10](https://github.com/marcuscanuto/Servidores/blob/main/APACHE10.png)

![apache11](https://github.com/marcuscanuto/Servidores/blob/main/APACHE11.png)

Dentro do arquivo apache2.conf, podemos encontrar o trecho de código referente ao **<Directory /usr/share>**. Nele, a configuração `Require all granted `permite que todas as requisições tenham acesso ao conteúdo deste diretório. Para negar o acesso a esse diretório, devemos modificar a configuração para `Require all denied`. É importante lembrar que essa configuração pode ser útil em casos em que não queremos que determinados arquivos ou pastas do sistema de arquivos estejam disponíveis através do servidor web.

A configuração "Require all denied" no diretório /usr/share significa que nenhuma solicitação será permitida nesse diretório. O diretório /usr/share é um diretório do sistema que contém arquivos de dados compartilhados entre diferentes aplicativos instalados no sistema. Alguns desses arquivos podem ser críticos para o funcionamento do sistema e não devem ser acessados diretamente pelos usuários ou pelo servidor web. Além disso, permitir o acesso a este diretório pode potencialmente expor informações sensíveis ou permitir a execução de arquivos maliciosos. Portanto, é recomendável negar o acesso a este diretório para aumentar a segurança do sistema.


![apache12](https://github.com/marcuscanuto/Servidores/blob/main/APACHE12.png)

![apache13](https://github.com/marcuscanuto/Servidores/blob/main/APACHE13.png)

Para aplicar as mudanças que foram feitas na configuração do Apache, você precisa salvar e reiniciar o serviço. Para reiniciar, digite o seguinte comando no terminal: `/etc/init.d/apache2 restart`.

Depois de reiniciar, você pode verificar se tudo está funcionando corretamente com o comando: `/etc/init.d/apache2 status`. Ele exibirá o status atual do serviço e você poderá verificar se não há erros ou problemas.

Para reiniciar o serviço Apache, digite o comando `sudo /etc/init.d/apache2 restart` no terminal do seu sistema operacional.

![apache14](https://github.com/marcuscanuto/Servidores/blob/main/APACHE14.png)

Para verificar o status atual do serviço Apache, digite o comando `sudo /etc/init.d/apache2 status` no terminal do seu sistema operacional. Este comando exibirá se o serviço está em execução ou não.

![apache15](https://github.com/marcuscanuto/Servidores/blob/main/APACHE15.png)

![apache16](https://github.com/marcuscanuto/Servidores/blob/main/APACHE16.png)

#

O diretório "sites-available" é uma pasta padrão do servidor web Apache 2 que contém arquivos de configuração de sites disponíveis para serem usados no servidor. Cada arquivo de configuração nessa pasta representa um site disponível que pode ser habilitado ou desabilitado para que o Apache saiba quais sites deve ou não atender.

Quando você instala o servidor Apache2 em seu sistema, dois arquivos são criados nesse diretório: "000-default.conf" e "default-ssl.conf". Esses arquivos contêm configurações padrão que permitem que você comece a hospedar sites imediatamente após a instalação.

Para adicionar um novo site ao seu servidor Apache, você pode criar um novo arquivo de configuração nessa pasta, definindo as configurações específicas do seu site, como o nome do host, a porta, o caminho para o diretório raiz, as configurações de segurança e outras configurações relevantes. 

Para criar uma cópia do arquivo "000-default.conf" com um novo nome, por exemplo, "010-canuto.conf", você pode usar o comando `cp 000-default.conf 010-canuto.conf`. Isso criará uma cópia do arquivo de configuração para o seu site com o nome que você escolheu. A partir daí, você pode editar o arquivo para personalizar as configurações do site e habilitá-lo no servidor.


![apache17](https://github.com/marcuscanuto/Servidores/blob/main/APACHE17.png)

Para ativar a configuração do site "010-canuto.conf" no servidor Apache, utilize o comando `a2ensite 010-canuto.conf`. Em seguida, reinicie o Apache com o comando `/etc/init.d/apache2 restart` e verifique se a configuração foi aplicada corretamente usando o comando `/etc/init.d/apache2 status`.

![apache18](https://github.com/marcuscanuto/Servidores/blob/main/APACHE18.png)

Por padrão, a configuração "000-default.conf" vem habilitada no Apache. No entanto, se você deseja desabilitar essa configuração, pode utilizar o comando `a2dissite 000-default.conf`. Após executar este comando, reinicie o Apache com o comando `/etc/init.d/apache2 restart` e verifique se as configurações foram aplicadas corretamente com o comando `/etc/init.d/apache2 status`.


![apache19](https://github.com/marcuscanuto/Servidores/blob/main/APACHE19.png) 

Após desabilitar a configuração padrão e ativar a nossa configuração personalizada, podemos modificá-la para utilizar o nosso domínio personalizado. Para isso, acessamos o arquivo de configuração "010-canuto.conf" e removemos o símbolo '#' da linha que define o "ServerName".  Em seguida, modificamos a URL para a URL que iremos utilizar no futuro com DNS, que neste caso é  www.canuto.com. Também alteramos o endereço de e-mail do "ServerAdmin" de "webmaster@localhost" para o nosso endereço de e-mail pessoal, no exemplo dado, canuto.marcus@acad.ifma.edu.br. É importante lembrar que estas configurações devem estar de acordo com o domínio e o e-mail utilizado pelo site em questão.

![apache20](https://github.com/marcuscanuto/Servidores/blob/main/APACHE20.png)  

![apache21](https://github.com/marcuscanuto/Servidores/blob/main/APACHE21.png)

Após editar o arquivo de configuração "010-canuto.conf", é necessário reiniciar o servidor Apache com o comando `/etc/init.d/apache2 restart` e verificar seu status com o comando `/etc/init.d/apache2 status`.  

![apache22](https://github.com/marcuscanuto/Servidores/blob/main/APACHE22.png)

### Inserindo site no servidor

Vamos remover o site padrão do Apache que está localizado na pasta /var/www/html. Para isso, basta acessar essa pasta e digitar o comando `rm index.html`, que irá excluir o arquivo index.html presente nessa pasta e verificamos se não tem nada com o comando `ls`.

![apache23](https://github.com/marcuscanuto/Servidores/blob/main/APACHE23.png)

Para personalizar a página inicial do Apache, podemos acessar o site https://html5up.net/, onde encontramos diversos modelos de sites em HTML disponíveis para download. Escolha o modelo de sua preferência e faça o download do arquivo compactado.

![apache24](https://github.com/marcuscanuto/Servidores/blob/main/APACHE24.jpeg)

Para baixar um site HTML do https://html5up.net/, primeiro certifique-se de estar dentro do diretório correto, que é /var/www/html. Em seguida, acesse o site, escolha o template desejado e copie o link de download. Depois, digite o comando `wget --no-check-certificate link_de_download` (sem as aspas), substituindo "link_de_download" pelo link copiado. Por exemplo, `wget --no-check-certificate https://html5up.net/halcyonic/download`. Isso fará o download do template para o diretório atual. No final execute o comando `ls` para ver se o arquivo foi baixado e está compactado.

![apache25](https://github.com/marcuscanuto/Servidores/blob/main/APACHE25.png)

Use o comando `unzip download` para descompactar o arquivo. depois use o comandon `ls` para ver os arquivos descompactados.

![apache26](https://github.com/marcuscanuto/Servidores/blob/main/APACHE26.png)

Devemos remover o arquivo downloads já que não vamos mais utilizar. Utilize o seguinte comando `rm download`

![apache27](https://github.com/marcuscanuto/Servidores/blob/main/APACHE27.png)

Para realizar o teste execute o endereço do seu servidor no navegador para ver a página adicionada.

![apache28](https://github.com/marcuscanuto/Servidores/blob/main/APACHE28.jpeg)

Apache finalizado.



#


# MySQL, PHP e phpMyAdmin

O **MySQL** é um sistema de gerenciamento de banco de dados relacional (RDBMS) de código aberto. Ele utiliza a linguagem SQL (Structured Query Language) para gerenciar o armazenamento, organização e recuperação de dados em bancos de dados relacionais. O MySQL é amplamente utilizado em aplicações web, como sites e sistemas de gerenciamento de conteúdo, por sua eficiência, escalabilidade e confiabilidade. Ele suporta vários sistemas operacionais, incluindo Linux, Windows e Mac OS, e oferece uma ampla gama de recursos avançados, como replicação de dados, clustering e particionamento de tabelas. O MySQL é mantido e desenvolvido pela Oracle Corporation e é um dos bancos de dados mais populares e amplamente utilizados em todo o mundo.


**O PHP** é uma linguagem de programação de código aberto amplamente utilizada para desenvolvimento web. Ela é especialmente adequada para criar aplicativos dinâmicos e interativos que se comunicam com bancos de dados. O PHP é executado no lado do servidor e pode ser incorporado em HTML para criar páginas da web dinâmicas. Ele oferece muitos recursos avançados, como gerenciamento de sessões, acesso a bancos de dados, criptografia de dados e manipulação de arquivos. O PHP é compatível com uma ampla gama de servidores web, incluindo Apache, Nginx e IIS, e é compatível com muitos bancos de dados, incluindo MySQL, PostgreSQL e SQLite. O PHP é mantido e desenvolvido por uma comunidade ativa de desenvolvedores em todo o mundo e é uma das linguagens de programação mais populares para desenvolvimento web.

###  Instalação 


Para instalar o PHP em um servidor, é necessário usar o comando `apt-get install php libapache2-mod-php`, que instala o pacote de instalação da linguagem PHP, bem como o módulo libapache2-mod-php do Apache, que permite que o servidor Apache interprete e execute scripts PHP.

Já para instalar o MySQL, basta utilizar o comando `apt install MySQL-server`, que fará o download e a instalação do servidor MySQL em seu servidor. Com essas etapas concluídas, será possível começar a criar aplicativos web dinâmicos e interativos usando PHP e MySQL.

###  Configurando

Após a instalação do PHP, é necessário reiniciar os serviços do Apache2 para que as alterações tenham efeito. Isso pode ser feito por meio do comando `systemctl restart apache2`, que reinicia o servidor Apache2 e aplica as alterações feitas no PHP. Dessa forma, o servidor estará pronto para executar scripts PHP e servir páginas web dinâmicas e interativas.

![mysql1](https://github.com/marcuscanuto/Servidores/blob/main/mysql1.png)


Para criar um diretório para arquivos PHP em um servidor, é necessário acessar a pasta "/var/www/html" por meio do comando "cd /var/www/html" e criar uma nova pasta chamada "php" usando o comando "mkdir php". Em seguida, é preciso acessar essa nova pasta usando o comando "cd php" e criar um arquivo chamado "index.php" usando o comando "touch index.php".

Para editar o arquivo "index.php", pode-se usar o comando "nano index.php" e adicionar o código desejado. Esse código irá definir o conteúdo da página web que será exibido no navegador quando o arquivo "index.php" for acessado. Com esses passos, será possível criar e editar arquivos PHP em um servidor web.

![mysql2](https://github.com/marcuscanuto/Servidores/blob/main/mysql2.png)

Após seguir os passos anteriores para criar um diretório para arquivos PHP em um servidor, é possível acessar o servidor pelo navegador da web. Para fazer isso, é necessário inserir o endereço IP do servidor na barra de endereço do navegador, seguido por "/php".

![mysql3](https://github.com/marcuscanuto/Servidores/blob/main/mysql3.jpeg)


Também é possível configurar o PHP no arquivo de configuração do servidor. Para isso, é preciso abrir o arquivo "php.ini" usando o editor de texto "nano" e especificar as configurações desejadas. O arquivo "php.ini" está localizado no diretório "/etc/php/VERSÃO/apache2", onde "VERSÃO" refere-se à versão do PHP instalada no servidor.

![mysql4](https://github.com/marcuscanuto/Servidores/blob/main/mysql4.png)


Depois de concluir a instalação do MySQL, é recomendável realizar algumas configurações iniciais. Para isso, é possível utilizar o comando `mysql_secure_installation`.

Para verificar se o MySQL está funcionando corretamente, podemos utilizar o comando `systemctl status mysql` para visualizar o status do serviço. Assim, é possível garantir que tudo esteja em ordem e pronto para ser utilizado.

![mysql5](https://github.com/marcuscanuto/Servidores/blob/main/mysql5.png)

Vamos adicionar o PhpMyAdmin à nossa instalação, o que pode ser feito com o comando `apt install phpmyadmin`. Após a conclusão da instalação, reiniciamos o servidor Apache com o comando `systemctl restart apache2`.

Depois disso, é só acessar o menu de configuração - Por exemplo, em endereço_do_servidor/phpmyadmin - e pronto! Agora é possível utilizar o PhpMyAdmin para gerenciar o banco de dados MySQL de forma mais fácil e intuitiva.

![mysql6](https://github.com/marcuscanuto/Servidores/blob/main/mysql6.png)


# Serviço DNS

![DNS1](https://github.com/marcuscanuto/Servidores/blob/main/bind.png)

DNS (Domain Name System) é um serviço que traduz nomes de domínio legíveis por humanos, como exemplo.com, em endereços IP numéricos, como 192.0.2.1, que são usados pelos computadores para se comunicar uns com os outros na Internet. Quando um usuário digita um nome de domínio em seu navegador, o navegador faz uma solicitação ao servidor DNS para obter o endereço IP correspondente. O servidor DNS, por sua vez, responde com o endereço IP correto, permitindo que o navegador se conecte ao servidor da web e carregue o site. O DNS é fundamental para o funcionamento da Internet, pois permite que os usuários acessem sites e serviços usando nomes de domínio fáceis de lembrar em vez de endereços IP complexos.

### Baixando e instalando

Uma maneira de baixar e instalar o BIND9, que é um software de servidor DNS de código aberto, é através da digitação do seguinte comando no terminal: `apt install bind9 bind9-utils bind9-doc`. Esse comando instalará o BIND9 juntamente com seus utilitários e documentação associados.

O pacote **bind9** contém todos os arquivos necessários para instalar e executar o servidor DNS BIND9. Isso inclui os arquivos de configuração que permitem personalizar as configurações do servidor, bem como os pacotes e executáveis necessários para executar o servidor de DNS BIND9 com segurança e estabilidade.

O pacote **bind9-utils** contém utilitários e ferramentas adicionais relacionados ao BIND9, que oferecem recursos avançados para os usuários e administradores de DNS. O utilitário "dig" permite realizar consultas de DNS, enquanto o utilitário "nslookup" permite realizar resolução de nomes de domínio, entre outros. Essas ferramentas ajudam na solução de problemas e na administração de servidores de DNS.

O pacote **bind9-doc** contém documentação e manuais detalhados relacionados ao BIND9. Isso inclui o manual do usuário, manual do administrador e documentação técnica. Essa documentação ajuda os usuários e administradores a entender melhor o funcionamento do BIND9, a configurar e personalizar as configurações do servidor, além de solucionar problemas relacionados ao DNS.

#

Podemos encontrar **os arquivos de configuração** no caminho `/etc/bind`

![DNS2](https://github.com/marcuscanuto/Servidores/blob/main/bind2.png)

Os arquivos "db.0", "db.255", "db.empty", "db.local" e "db.root" são arquivos de zona que contêm informações básicas sobre os endereços IP e nomes de domínio e são usados como modelos para a criação de novas zonas de DNS. Por exemplo, o arquivo "db.local" contém um modelo de zona para nomes de domínio que não são usados na Internet e são usados apenas em redes locais.

O arquivo "named.conf.default-zones" é um arquivo de configuração que define as zonas de DNS padrão que devem ser criadas automaticamente pelo BIND9. Essas zonas incluem a zona "localhost" e a zona "127.in-addr.arpa", que são usadas para resolver nomes de domínio para endereços IP localmente.

O arquivo "named.conf.options" é um arquivo de configuração que contém opções de configuração gerais para o servidor BIND9. Essas opções incluem configurações de cache, limites de consultas, segurança e outras configurações relacionadas ao desempenho e segurança do servidor de DNS.

O arquivo "named.conf.local" é um arquivo de configuração que contém informações específicas sobre as zonas de DNS que o servidor BIND9 deve hospedar. Essas informações incluem nomes de domínio, endereços IP e servidores de nomes autoritativos que são responsáveis pela zona.

O arquivo "named.conf" é o arquivo de configuração principal do servidor BIND9 e inclui outros arquivos de configuração e define as configurações globais do servidor.

O arquivo "named.rfc1912.zones" é um arquivo de configuração que define as zonas de DNS que são sugeridas pela RFC 1912 para uso em redes locais. Essas zonas incluem a zona "0.in-addr.arpa" e a zona "255.in-addr.arpa", que são usadas para resolver endereços IP especiais.

O arquivo "named.conf.local.dpkg-dist" é um arquivo de configuração de backup que é criado durante a instalação do BIND9. Ele contém as configurações padrão para o arquivo "named.conf.local".

O arquivo "bind.keys" contém as chaves de assinatura de zona usadas para validar as respostas DNSSEC (DNS Security Extensions) que são recebidas pelo servidor de DNS BIND9. Essas chaves são usadas para garantir a autenticidade e integridade das informações de DNS que são transmitidas pela Internet.


Você pode acessar o arquivo de log do servidor de DNS BIND9 usando o comando `journalctl -u named.service`. Esse comando exibe o registro do serviço "named" que é usado pelo BIND9, permitindo que você visualize as mensagens de log do servidor de DNS. Com isso, você pode monitorar o desempenho do servidor, diagnosticar problemas e solucionar erros.

![DNS3](https://github.com/marcuscanuto/Servidores/blob/main/bind3.png)

#

### Configurando Bind9

Para criar um novo arquivo de zona de DNS para o domínio "canuto.com", é possível copiar o arquivo de zona padrão "db.local" e renomeá-lo como "db.canuto.com" usando o comando `cp nome do arquivo nome_do_novo_arquivo`. Com esse comando, você está fazendo uma cópia do arquivo de zona existente e dando um novo nome a ele, que corresponde ao nome do domínio que você deseja configurar. Esse novo arquivo de zona pode ser modificado com as informações específicas do domínio "canuto.com" que você deseja hospedar no servidor DNS BIND9.

![DNS4](https://github.com/marcuscanuto/Servidores/blob/main/bind4.png)

Entre no arquivo para realizar a configuração.

![DNS5](https://github.com/marcuscanuto/Servidores/blob/main/bind5.png)


O TTL (Time-to-Live) é um valor que define quanto tempo a cache do servidor mantém as informações de um domínio antes de atualizá-las. Esse valor não deve ser alterado a menos que necessário.

Já o registro SOA (Start of Authority) da zona contém informações de autoridade, como o nome do servidor primário (por padrão, o localhost) e o endereço de e-mail do administrador (geralmente configurado como root.localhost). Nesse caso, vamos alterar essas informações para **servidor.canuto.com** e **root.canuto.com**.

As outras configurações presentes no registro SOA, como o serial, refresh, retry, expire e negative cache TTL, não precisam ser alteradas no momento.


Nas próximas linhas, faremos algumas modificações na zona DNS. A primeira mudança será definir o nome do servidor DNS como "canuto.com" para o domínio raiz, representado pelo "@", através da linha "@ IN NS canuto.com".

Em seguida, definiremos o endereço IPv4 do servidor DNS como "192.168.2.107" com a linha "IN A 192.168.2.107".

Também criaremos um registro A para um host com o nome "servidor" e o endereço IPv4 correspondente "192.168.2.107" através da linha "servidor IN A 192.168.2.107".

Por fim, definiremos um registro A para um host com o nome "www" e o endereço IPv4 correspondente "192.168.2.107" com a linha "www IN A 192.168.2.107".

**"@ IN NS canuto.com."** define que o servidor DNS para o domínio raiz (representado por "@") é "elvis.com".

**"IN A 192.168.2.107"** especifica o endereço IPv4 do servidor DNS como "192.168.43.227".

"servidor IN A 192.168.2.107" cria um registro A para o host com o nome "servidor" e o endereço IPv4 correspondente "192.168.43.227".

"www IN A 192.168.2.107" cria um registro A para o host com o nome "www" e o endereço IPv4 correspondente "192.168.43.227".

> Para que o DNS seja capaz de direcionar os nomes de domínio para seus respectivos endereços IP, é necessário especificar o endereço IP do servidor em que o DNS está sendo configurado. Portanto, é importante garantir que o endereço IP informado seja o correto e corresponda ao servidor DNS que está sendo utilizado.

![DNS6](https://github.com/marcuscanuto/Servidores/blob/main/bind6.png)

> Salve e reinicie para atualizar as configurações. 
> `sudo service bind9 restart` - reinicia o bind9
> `sudo service bind9 status` - verifica status 



#




A próxima etapa consiste em criar a zona DNS no servidor. Para isso, devemos adicionar a seguinte configuração no arquivo **named.conf.local**:

`zone "canuto.com" {  
    type master;  
    file "/etc/bind/db.canuto.com";
};`

Certifique-se de que o nome do domínio definido na configuração corresponde ao nome do arquivo de zona que você configurou anteriormente. Além disso, é importante garantir que as chaves estejam corretas e escritas sem erros. 

![DNS7](https://github.com/marcuscanuto/Servidores/blob/main/bind7.png)

> Salve e reinicie. 


#


Para criar a zona reversa do nosso domínio, é necessário copiar o arquivo "db.127" e renomeá-lo para "db.seu_ip_ao_contrario.in-addr.arpa". Por exemplo, se o seu IP for 192.168.2.107, o nome do arquivo será "db.107.2.168.192.in-addr.arpa".
 
![DNS8 errata](https://github.com/marcuscanuto/Servidores/blob/main/bind8.png)

Vamos modificar o arquivo db.seu_ip_ao_contrario.in-addr.arpa da mesma forma que fizemos com o arquivo db.elvis.com, mas agora aplicando de forma inversa.

**"@ IN NS servidor.canuto.com."** define que o servidor de nomes autoritativo para essa zona é servidor.canuto.com.

**IN PTR servidor.canuto.com.:** define um registro PTR (Pointer) que associa o endereço IP 192.168.2.107 ao nome de domínio servidor.canuto.com.

**107 IN PTR servidor.canuto.com.:** define um registro PTR que associa o endereço IP 192.168.2.107 ao nome de domínio servidor.canuto.com.

**107 IN PTR [www](http://www/).:** define um registro PTR que associa o endereço IP 192.168.2.107 ao nome de domínio [www](http://www/).

![DNS9](https://github.com/marcuscanuto/Servidores/blob/main/bind9.png)

> salve e reinicie o bind9.

É necessário adicionar uma configuração para a zona reversa no arquivo named.conf.local:

 `zone "2.168.192.in-addr.arpa"{  `

 `type master;  `

 `file "/etc/bind/db.2.168.192.in-addr.arpa";  `

 `};`

![DNS10](https://github.com/marcuscanuto/Servidores/blob/main/bind10.png)

> Salve, reinicie e verifique o status.

Para configurarmos um servidor de DNS externo que possa ser consultado pelo nosso servidor quando ele não souber as respostas, vamos editar o arquivo named.conf.options. Nesse arquivo, há uma seção chamada "forwarders" que já está comentada por padrão. Para habilitá-la, basta** remover o caractere de comentário ( # ). Em seguida, adicione o endereço IP do servidor DNS externo que você deseja utilizar como forwarder.** Certifique-se de que está adicionando o endereço IP corretamente e salve as alterações no arquivo.

> Salve e reinicie. 

![DNS11](https://github.com/marcuscanuto/Servidores/blob/main/bind11.png)

Para configurar o seu computador para utilizar o servidor DNS que você acabou de configurar, você precisa editar o arquivo /etc/resolv.conf e adicionar o endereço IP do seu servidor DNS. Isso permitirá que o seu computador consulte o servidor DNS local sempre que precisar resolver nomes de domínio. Lembre-se de que, dependendo da sua distribuição Linux, pode haver diferentes formas de configurar as configurações de rede.

![DNS12](https://github.com/marcuscanuto/Servidores/blob/main/bind12.png)

Para testar podemos utilizar do comando `nslookup ip_ou nslookup ip_dominio`

![DNS13](https://github.com/marcuscanuto/Servidores/blob/main/bind13.png)


Teste também pelo seu navegador.



# FTP

FTP (File Transfer Protocol) é um protocolo de transferência de arquivos utilizado para transferir arquivos entre dois computadores conectados à internet.

Ele foi desenvolvido para permitir que os usuários transfiram arquivos de forma eficiente e confiável, sendo muito utilizado para publicar páginas da web e enviar e-mails.

O FTP utiliza uma conexão de rede TCP (Transmission Control Protocol) para transferir os arquivos e permite que os usuários façam upload e download de arquivos de um servidor FTP remoto.

O protocolo também inclui recursos para autenticação de usuários, listagem de diretórios remotos, criação de diretórios e renomeação de arquivos.

### Instalando FTP

Execute o comando `apt install proftpd`

### Configurando 

Antes de fazer a configuração, vamos acessar o arquivo /etc/proftpd/proftpd.conf. Nele, vamos alterar o nome do servidor de "Debian" para "canuto"

![ftp3](https://github.com/marcuscanuto/Servidores/blob/main/FTP3.png)

Em seguida, vamos alterar a configuração "ShowSymLinks" para "off". Essa configuração determina se os links do sistema serão visíveis ou não para o usuário. Nesse caso, queremos que eles não sejam visíveis.

![ftp4](https://github.com/marcuscanuto/Servidores/blob/main/FTP4.png)

Vamos agora descomentar as configurações "DefaultRoot~" e "RequireValidShell off". A configuração "DefaultRoot" define o diretório inicial padrão para o usuário FTP após o login. No nosso caso, o sinal "~" representa o diretório home do usuário, o que significa que, após o login, o usuário será direcionado para o seu diretório home no servidor. Já a configuração "RequireValidShell off" define se usuários com um shell inválido podem fazer login no servidor FTP. Neste caso, definimos o valor como "off", o que permite que qualquer usuário faça login, mesmo que o shell listado em /etc/passwd seja inválido.

![ftp5](https://github.com/marcuscanuto/Servidores/blob/main/FTP5.png)

No final do arquivo de configuração /etc/proftpd/proftpd.conf, vamos adicionar as seguintes configurações: TransferRate RETR 30:100 e RootLogin Off. A configuração TransferRate RETR 30:100 define o limite de taxa de transferência de download para os arquivos, com um intervalo de 30 a 100 KB/s. Já a configuração RootLogin Off desabilita o login de usuários com o usuário root, o que aumenta a segurança do servidor.

![ftp6](https://github.com/marcuscanuto/Servidores/blob/main/FTP6.png)

Para reiniciar o serviço, utilize o comando `systemctl restart proftpd` e para verificar o status do serviço utilize o comando `systemctl status proftpd`

![ftp7](https://github.com/marcuscanuto/Servidores/blob/main/FTP7.png)

Para utilizar o FTP, precisamos criar um usuário. Para fazer isso, utilizamos o comando adduser seguido do nome de usuário desejado. Em seguida, é necessário definir uma senha para esse usuário. É importante não esquecer a senha, pois ela será necessária para fazer login no FTP com esse usuário.

![ftp8](https://github.com/marcuscanuto/Servidores/blob/main/FTP8.png)

Depois de criar o usuário, será exibido um formulário opcional que pode ser preenchido ou pulado pressionando Enter. Em seguida, é necessário modificar o arquivo /etc/passwd para mudar a pasta do usuário criado para /home/usuarioftp1/ftp e o shell para /usr/sbin/nologin. É importante ter cuidado ao modificar essa configuração, pois pode resultar na perda de acesso ao servidor. Lembre-se de modificar somente o usuário que foi criado e foi especificado anteriormente o valor "RequireValidShell off".

![ftp9](https://github.com/marcuscanuto/Servidores/blob/main/FTP9.png)

Agora, vamos criar a pasta "ftp" dentro da pasta do usuário "usuarioftp1", que definimos anteriormente como "/home/usuarioftp1/ftp". Para isso, navegue até a pasta "/home" e depois para a pasta do usuário "usuarioftp1". Já dentro desta pasta, digite o comando "mkdir ftp" para criar a pasta "ftp". Feito isso salve e reinicie.

![ftp10](https://github.com/marcuscanuto/Servidores/blob/main/FTP10.png)

Agora, é necessário alterar as permissões da pasta recém-criada usando os comandos chown usuarioftp1:usuarioftp1 ftp e chmod 770 ftp. O primeiro comando muda o proprietário da pasta "ftp" para o usuário "usuarioftp1", uma vez que a pasta foi criada com o usuário "root" e, portanto, somente o usuário "root" tinha permissões sobre ela. Já o segundo comando modifica as permissões de acesso à pasta "ftp". O número "770" representa as permissões para o proprietário, o grupo proprietário e outros usuários, respectivamente. No primeiro dígito, "7" define as permissões do proprietário do arquivo, permitindo que o usuário "usuarioftp1" possa ler, gravar e executar. O segundo dígito também é "7", que define as permissões do grupo proprietário com as mesmas permissões do proprietário. No terceiro dígito, "0" define que os outros usuários não têm permissão de leitura, gravação ou execução.



![ftp11](https://github.com/marcuscanuto/Servidores/blob/main/FTP11.png)


Agora é possível conectar ao servidor FTP criado. Para se conectar, digite a URL ftp://ip_do_seu_servidor na página de "outros dispositivos" no gerenciador de arquivos. 

![ftp12](https://github.com/marcuscanuto/Servidores/blob/main/FTP100.png)

Verificando o pdf pelo nosso servidor.

![ftp13](https://github.com/marcuscanuto/Servidores/blob/main/FTP120.png)


# Samba

O Samba é um software livre que fornece serviços de compartilhamento de arquivos e impressoras em redes com sistemas operacionais diferentes. Ele permite que dispositivos com sistemas operacionais Windows, macOS e Linux possam compartilhar pastas e arquivos em uma rede, utilizando o protocolo SMB/CIFS (Server Message Block/Common Internet File System).

Além do compartilhamento de arquivos, o Samba também permite o compartilhamento de impressoras em rede e pode ser integrado a um diretório LDAP ou a um Active Directory para autenticação de usuários e grupos. O Samba é uma ferramenta poderosa para facilitar a comunicação e o compartilhamento de recursos em uma rede de computadores.


### Instalando o Samba

`Utilize o comando apt install samba samba-common`

### Configurando o Samba

**Um breve resumo**

As seções do arquivo smb.conf são utilizadas para definir diferentes conjuntos de configurações que afetam diferentes áreas ou recursos do servidor Samba.

A seção [global] é a principal seção do arquivo smb.conf e contém as configurações que afetam todo o servidor Samba. As configurações dentro desta seção são aplicadas globalmente, ou seja, afetam todos os compartilhamentos e usuários.

A seção [homes] é usada para definir as configurações que afetam as pastas home de cada usuário. Essas configurações são aplicadas apenas para o diretório home de cada usuário.

A seção [printers] é usada para configurar e gerenciar as impressoras na rede. As configurações dentro desta seção afetam todos os recursos de impressão compartilhados na rede.

A seção [QualquerNome] é uma seção personalizada, onde é possível definir configurações específicas e informações adicionais sobre um compartilhamento personalizado. Esta seção é usada para definir e configurar compartilhamentos personalizados que não se enquadram nas outras seções padrão.


# 

netbios name: Define o nome do servidor na rede. Isso é útil para identificar e acessar o servidor de outros dispositivos na rede.

workgroup: Define o nome do grupo de trabalho ou domínio ao qual o servidor pertence. Isso é importante para garantir a compatibilidade com outros dispositivos na rede.

server string: Define uma string de descrição do servidor que é exibida para os usuários que acessam o servidor. Isso é útil para identificar e diferenciar o servidor de outros dispositivos na rede.

security: Define o modo de segurança que será utilizado pelo servidor Samba. No caso do nosso exemplo, definimos o modo de segurança de usuário, que exige autenticação para acessar o compartilhamento.

path: Define o caminho para o diretório que será compartilhado. Isso é importante para garantir que o compartilhamento esteja apontando para o diretório correto.

guest ok: Permite que usuários não autenticados acessem o compartilhamento. Essa configuração é útil para permitir que usuários convidados possam acessar o compartilhamento sem a necessidade de autenticação.

browseable: Permite que o compartilhamento seja listado pelos clientes. Isso é útil para permitir que os usuários vejam e acessem o compartilhamento na rede.

writeable: Permite que os usuários possam escrever arquivos no compartilhamento. Essa configuração é útil para permitir que os usuários possam salvar e compartilhar arquivos no compartilhamento.

printable: Permite a impressão de arquivos do compartilhamento. Essa configuração é útil para permitir que os usuários possam imprimir arquivos diretamente do compartilhamento.

create mask: Define as permissões dos arquivos criados pelos usuários no compartilhamento. Essa configuração é importante para garantir que os usuários possam acessar e editar os arquivos criados no compartilhamento de acordo com as permissões corretas.

#

Para obter uma compreensão mais abrangente, tente combinar os significados de cada número.

**0000:** Nenhum acesso para o usuário proprietário, nenhum acesso para o grupo proprietário e nenhum acesso para outros usuários.  
**0001:** Permissão de execução para outros usuários.  
**0002:** Permissão de escrita para outros usuários.  
**0003:** Permissão de escrita e execução para outros usuários.  
**0004:** Permissão de leitura para outros usuários.  
**0005:** Permissão de leitura e execução para outros usuários.  
**0006:** Permissão de leitura e escrita para outros usuários.  
**0007:** Permissão de leitura, escrita e execução para outros usuários.  
**0010:** Permissão de execução para o grupo proprietário.  
**0020:** Permissão de escrita para o grupo proprietário.  
**0030:** Permissão de escrita e execução para o grupo proprietário.  
**0040:** Permissão de leitura para o grupo proprietário.  
**0050:** Permissão de leitura e execução para o grupo proprietário.  
**0060:** Permissão de leitura e escrita para o grupo proprietário.  
**0070:** Permissão de leitura, escrita e execução para o grupo proprietário.  
**0100:** Permissão de execução para o proprietário do arquivo.  
**0200:** Permissão de escrita para o proprietário do arquivo.  
**0300:** Permissão de escrita e execução para o proprietário do arquivo.  
**0400:** Permissão de leitura para o proprietário do arquivo.  
**0500:** Permissão de leitura e execução para o proprietário do arquivo.  
**0600:** Permissão de leitura e escrita para o proprietário do arquivo.  
**0700:** Permissão de leitura, escrita e execução para o proprietário do arquivo.  

**"force create mode":** Esta opção força as permissões dos arquivos criados pelos usuários no compartilhamento, garantindo que as permissões corretas sejam aplicadas aos arquivos.
  
**"Comment":** Esta opção permite definir um comentário descritivo sobre o compartilhamento, tornando mais fácil para os usuários identificarem o objetivo do compartilhamento.  
**"valid users":** Esta opção permite especificar uma lista de usuários autorizados a acessar o compartilhamento, com a opção "%U" permitindo acesso para todos os usuários.  

**"hosts allow":** Esta opção permite definir uma lista de hosts ou sub-redes que têm permissão para acessar o compartilhamento.  

**"read only":** Esta opção define se o compartilhamento é somente leitura ou não, permitindo que os usuários possam ou não editar os arquivos 
compartilhados.  

**"directory mask":** Esta opção define as permissões dos diretórios criados pelos usuários no compartilhamento, garantindo que os usuários tenham o acesso necessário aos diretórios.  

**"print ok":** Esta opção permite que as impressoras sejam compartilhadas no compartilhamento, tornando-as disponíveis para os usuários que têm acesso.






#


Antes de prosseguirmos com a configuração, é recomendável fazer uma cópia de backup do arquivo de configuração smb.conf que está localizado na pasta /etc/samba. Para fazer isso, utilize o comando "cp" para copiar o arquivo para um local seguro, como uma pasta de backup. Dessa forma, caso ocorra algum erro ou problema durante a configuração, você poderá restaurar facilmente as configurações anteriores do arquivo de backup. `cp smb.conf nome do backup`

Apague todas as configurações do arquivo **smb.conf**. pode utilizar `ctrl + k` para apagar as linhas.

As configurações que iremos colocar no smb.conf são essas : 

`[global]  `

`netbios name = usuarioftp1  `

`workgroup = usuarioftp1  `

`server string = Servidor Alunos  `

`security = user  `


`[public]  `

`path = /home/samba  `

`guest ok = yes  `

`browseable = yes  `

`writeable = yes  `

`printable = no  `

`create mask = 0777  `

`force create mode = 0777  `


`[printers]  `

`comment = Compartilhando as Impressoras  `

`print ok = yes  `

`guest ok = yes  `

`path = /var/spool/samba  `


`[canuto]  `

`Comment = Diretórios dos alunos  `

`path = /etc/samba/canuto  `

`valid users = usuarioftp1  `

`create mask = 0777  `

`force create mode = 0777  `

`read only = no`  




![smbd1](https://github.com/marcuscanuto/Servidores/blob/main/samba1.png)

Feito a configuração salve e reinicie o serviço com os comandos `systemctl restart smbd` para reiniciar e `systemctl status para verificar o status`


![smbd2](https://github.com/marcuscanuto/Servidores/blob/main/samba2.png)

Nesta etapa, vamos criar as pastas que foram listadas nas configurações e definir as permissões necessárias para que elas possam ser acessadas. Primeiramente, criamos a pasta "canuto" utilizando o comando `mkdir nome_da_pasta`. Em seguida, listamos as permissões da pasta utilizando o comando `ls -l`. Depois, alteramos o usuário da pasta para "usuárioftp1" utilizando o comando `chown usuário:grupo_do_usuário pasta`. Por fim, utilizamos o comando `chmod 777 pasta` para alterar as permissões da pasta, permitindo que ela seja totalmente aberta. É importante ressaltar que essa ação pode gerar falhas de segurança, portanto, é necessário ter cuidado ao conceder permissões totais às pastas.

feito a configuração deverá aparecer dessa forma:

![smbd3](https://github.com/marcuscanuto/Servidores/blob/main/samba3.png)

Para adicionar um novo usuário, utilize o comando `adduser nome_do_usuário`. É necessário fornecer uma senha segura para o novo usuário e preencher as informações solicitadas. Após a criação do usuário, é possível configurar suas permissões e grupos de acesso utilizando os comandos apropriados. É importante ter em mente que a criação de um novo usuário deve ser feita com cuidado e com atenção às políticas de segurança do sistema.

O samba já está pronto e podemos enviar arquivos para o servidor. Acesse no seu gerenciador de arquivo com `\\endereço_do_seu_servidor` faça o login com usuário e a senha.

![smbd4](https://github.com/marcuscanuto/Servidores/blob/main/samba4.jpeg) 


Verificando arquivo no servidor 


![smbd5](https://github.com/marcuscanuto/Servidores/blob/main/samba5.png) 


# DHCP


O DHCP (Dynamic Host Configuration Protocol) é um protocolo de rede usado para configurar dinamicamente as informações de rede necessárias para dispositivos se conectarem a uma rede. O DHCP é usado principalmente para atribuir endereços IP exclusivos a dispositivos em uma rede, juntamente com outras informações de rede, como máscara de sub-rede, gateway padrão e servidores DNS. O DHCP simplifica o processo de gerenciamento de rede, permitindo que os dispositivos sejam adicionados e removidos facilmente sem a necessidade de configuração manual das informações de rede.

### Instalando DHCP

Execute o comando `àpt install isc-dhcp-server`

### Configuração 

Antes de começarmos a usar o serviço DHCP, é necessário configurar o arquivo de configuração do servidor DHCP e definir qual interface de rede será usada. Para isso, precisamos descomentar a linha que indica o caminho do arquivo de configuração e definir a interface de rede a ser usada. Podemos encontrar a interface de rede correta usando o comando "ifconfig" e verificando qual interface tem o endereço IP da rede em que estamos conectados. No exemplo dado, a interface correta é "enp0s3".


![dhcp1](https://github.com/marcuscanuto/Servidores/blob/main/dhcp1.png)

![dhcp2](https://github.com/marcuscanuto/Servidores/blob/main/dhcp2.png)

Agora, é preciso acessar a pasta do serviço por meio do comando "cd /etc/dhcp/" e abrir o arquivo dhcpd.conf. Esse arquivo é responsável por configurar o servidor DHCP e definir as configurações de rede que ele deve oferecer aos clientes.

Para fazer as configurações, é necessário definir o "domain-name" com o nome do domínio que foi criado anteriormente, como o "canuto.com", e adicionar o endereço IP do servidor DNS na opção "domain-name-servers", que pode ser o endereço IP do próprio servidor ou de outro servidor DNS, como o 1.1.1.1 da CloudFLare.

Já para o "default lease time", que é o tempo em que o cliente pode utilizar o endereço IP atribuído antes de precisar renovar com o servidor DHCP, é possível definir um valor de 600. Por outro lado, o "max lease time" é o tempo máximo que o endereço IP pode ser mantido pelo cliente antes de precisar ser renovado. Nesse caso, é possível definir um valor de 7200.


![dhcp3](https://github.com/marcuscanuto/Servidores/blob/main/dhcp3.png)


A seguir, será necessário adicionar ao arquivo de configuração do DHCP um exemplo de configuração que inclui informações como o intervalo de endereços IP que serão fornecidos aos clientes, o servidor de DNS que será utilizado, o nome do domínio, o roteador padrão, o endereço de broadcast, o tempo de duração padrão do contrato de locação do endereço IP e o tempo máximo que um cliente pode manter um endereço IP antes de renová-lo. Um exemplo de configuração é o seguinte:

subnet 192.168.2.0 netmask 255.255.255.0 {  
  range 192.168.2.107 192.168.2.180;
  option domain-name-servers 192.168.2.107;
  option domain-name "canuto.com";
  option routers 192.168.2.1;
  option broadcast-address 192.168.2.255;
  default-lease-time 600;
  max-lease-time 7200;
}
 
![dhcp4](https://github.com/marcuscanuto/Servidores/blob/main/dhcp4.png)

#
Vamos agora entender o que cada opção presente no exemplo de configuração do servidor DHCP faz.

**Subnet 192.168.2.0 netmask 255.255.255.0:** Define o endereço IP e a máscara de sub-rede da rede. Nesse caso, o endereço IP é 192.168.2.107 e a máscara de sub-rede é 255.255.255.0, permitindo que a rede suporte até 256 hosts, excluindo o endereço de rede e o de broadcast.

**Range 192.168.2.107 192.168.2.180:** Estabelece o intervalo de endereços IP que os clientes poderão utilizar. No exemplo, o intervalo compreende de 192.168.2.107 a 192.168.2.180.

**Option domain-name-servers 192.168.2.107:** Indica o endereço do servidor DNS que será fornecido aos clientes.

**Option domain-name "canuto.com":** Define o nome do domínio que será fornecido aos clientes.

**Option routers 192.168.2.1:** Especifica o endereço do roteador padrão da rede. Nesse caso, o roteador padrão é o 192.168.2.1.

**Option broadcast-address 192.168.2.255:** Define o endereço de broadcast da rede.

**Default-lease-time 600:** Define o tempo de locação padrão para os endereços IP alocados aos clientes. No exemplo, o tempo padrão de locação é de 600 segundos (10 minutos).

**Max-lease-time 7200:** Define o tempo máximo de locação para os endereços IP alocados aos clientes. Nesse caso, o tempo máximo é de 7200 segundos (2 horas), o que significa que após 2 horas, o cliente deverá renovar a locação do endereço IP.

**ddns-update-style none:** Especifica como os registros DNS dinâmicos serão atualizados. A opção none significa que esses registros não serão atualizados automaticamente.

Verifique se o DHCP está rodando e funcionando corretamente.

![dhcp5](https://github.com/marcuscanuto/Servidores/blob/main/dhcp5.png)



# Monitorix

O Monitorix é uma ferramenta de monitoramento de sistema de código aberto que permite visualizar e acompanhar em tempo real o desempenho do sistema, como uso de CPU, memória, disco, rede, entre outras informações. Ele fornece gráficos e relatórios fáceis de ler e entender, tornando mais fácil para os administradores de sistemas identificarem possíveis problemas ou gargalos no sistema. Além disso, o Monitorix é fácil de instalar e configurar, e pode ser executado em uma variedade de plataformas Linux e BSD.


# 

### Instalando 

Utilize o comando  `sudo apt install monitorix`

### Acessando

Depois de instalado, para acessar o serviço do Monitorix, é necessário digitar o endereço IP do seu servidor na porta 8080, seguido por "/monitorix" no navegador. Por exemplo, se o endereço IP do seu servidor for 192.168.2.107, o endereço para acessar o Monitorix seria 192.168.2.107:8080/monitorix. Quando você acessa o Monitorix pela primeira vez, ele estará vazio, sem dados para exibir até que ele comece a coletar informações. 


![monitorix1](https://github.com/marcuscanuto/Servidores/blob/main/monitorix.png)




# Webmin


O Webmin é uma interface de gerenciamento de sistema baseada na web para sistemas operacionais baseados em Unix. Ele permite que os usuários administrem facilmente o sistema operacional, além de outras aplicações, como o Apache, o PHP, o MySQL e muitas outras, através de uma interface gráfica amigável e intuitiva. Com o Webmin, os usuários podem gerenciar usuários, grupos, serviços de rede, configurações de segurança e muito mais. Ele é uma ferramenta poderosa para administradores de sistemas que desejam gerenciar seus servidores de forma eficiente e fácil.


# 

### Instalando

Para instalar o Webmin, siga os seguintes passos: em primeiro lugar, utilize o comando `curl -o setup-repos.sh https://raw.githubusercontent.com/webmin/webmin/master/setup-repos.sh` para baixar o script. Em seguida, execute o comando `sh setup-repos.sh### ` no terminal. Por fim, rode o comando `apt-get install webmin` no terminal para concluir a instalação. 


### Acessando o webmin 

Para acessar o Webmin, você pode abrir um navegador web e digitar o endereço IP do seu servidor seguido de ":10000" na barra de endereço. Por exemplo, se o endereço IP do seu servidor for 192.168.0.100, você pode acessar o Webmin digitando "https://192.168.2.107:10000/" na barra de endereço do seu navegador. Lembre-se de adicionar "https://" antes do endereço IP para garantir que a conexão seja segura. Em seguida, você será redirecionado para a página de login do Webmin, onde poderá inserir suas credenciais de login para acessar o painel de controle do Webmin.

![webmin1](https://github.com/marcuscanuto/Servidores/blob/main/webmin1.png)

![webmin2](https://github.com/marcuscanuto/Servidores/blob/main/webmin2.jpeg)

# 

# Squid

O Squid é um servidor proxy de cache de internet que ajuda a melhorar a velocidade e a eficiência de uma rede, reduzindo a largura de banda necessária para acessar sites da web e otimizando o desempenho do tráfego da web. Ele funciona interceptando solicitações de clientes da rede e, em seguida, armazenando em cache os dados das solicitações para acelerar o acesso posterior. O Squid também pode ser usado para filtrar conteúdo da web e aplicar regras de acesso, permitindo que os administradores de rede controlem o acesso à Internet em uma organização. Ele é amplamente utilizado em empresas, escolas e outras instituições que precisam de uma solução de cache de internet escalável e eficiente.

# 

### Instalando o Squid

utilize o comando `apt install squid`

### Configurando squid

Antes de realizar a configuração do SQUID, é importante fazer um backup do arquivo de configuração original. O SQUID possui uma documentação bastante completa, portanto, caso haja dúvidas sobre algum parâmetro de configuração, é recomendável consultar a documentação. Neste guia, vamos focar na instalação do serviço. `cp /etc/squid/squid.conf /etc/squid/squid.conf.bkp` Após fazer o backup do arquivo de configuração original, é possível acessá-lo usando o comando "nano /etc/squid/squid.conf".

Já que fizemos o backup do arquivo de configuração do SQUID, podemos limpar o arquivo com segurança, usando o comando "echo" para escrever um "0" no arquivo e substituir todo o conteúdo anterior. O comando completo é `echo "0" > /etc/squid/squid.conf`.

coloque a seguinte configuração: 

![squid1](https://github.com/marcuscanuto/Servidores/blob/main/SQUID1.png)

> É importante verificar o significado de cada parâmetro no Squid Docs, a documentação oficial do Squid. Além disso, é crucial prestar atenção na ordem das configurações, pois isso pode afetar o funcionamento do serviço.

> Salve o arquivo.

# 

Agora, para criar o arquivo de sites proibidos, utilize o comando `touch /etc/squid/sitesproibidos`. Em seguida, adicione os sites que deseja bloquear editando o arquivo com o comando `nano /etc/squid/sitesproibidos`.

![squid2](https://github.com/marcuscanuto/Servidores/blob/main/SQUID2.png)

> Salve o arquivo.

#

Vamos alterar o valor do arquivo /proc/sys/net/ipv4/ip_forward de 0 para 1 usando o comando `echo 1 > /proc/sys/net/ipv4/ip_forward`.

Em seguida, vamos executar o comando `iptables -t nat -A POSTROUTING -o enp0s3 -s 192.168.2.0/24 -j MASQUERADE` no terminal para mascarar os endereços da rede.

Se o iptables ainda não estiver instalado, instale-o usando o comando `apt install iptables`.

Por fim, reinicie o serviço com o comando `/etc/init.d/squid restart` e verifique o status do serviço com o comando `/etc/init.d/squid status`.


![squid3](https://github.com/marcuscanuto/Servidores/blob/main/SQUID3.png)


### Teste

Configure o proxy no seu navegador edge colocando o endereço do seu servidor e a porta do serviço. O proxy pode ser encontrado em "configurações" no navegador. Salve

![squid4](https://github.com/marcuscanuto/Servidores/blob/main/SQUID4.png)

Testando no site bloqueado

![squid5](https://github.com/marcuscanuto/Servidores/blob/main/SQUID5.jpeg)



# 



# IPsec

O IPSec (Internet Protocol Security) é um protocolo de segurança utilizado para garantir a proteção das informações transmitidas pela internet, especialmente em redes corporativas ou de acesso remoto. Ele atua criptografando os dados que são transmitidos entre dispositivos, o que ajuda a garantir a confidencialidade das informações, além de garantir a integridade e autenticidade dos dados, evitando que sejam adulterados ou interceptados por terceiros. O IPSec é amplamente utilizado em VPNs (Redes Virtuais Privadas) e em conexões ponto a ponto entre dispositivos, proporcionando um alto nível de segurança na transmissão de dados.

###  Instalando IPsec

Para instalar execute o comando `apt-get install strongswa`

### Configurando 

Primeiramente, é necessário acessar o arquivo de configuração do IPSec, que está localizado em **/etc/ipsec.conf**. Para fazer isso, é possível utilizar o editor de texto Nano ou qualquer outro editor de preferência. Após abrir o arquivo de configuração, será possível realizar as modificações e configurações necessárias para que o IPSec funcione corretamente de acordo com as necessidades do sistema.

Para realizar as configurações necessárias do IPSec, é preciso descomentar os parâmetros específicos do arquivo de configuração, que estão comentados por padrão. Descomentar significa remover o caractere "#" no início da linha que define o parâmetro desejado, para que ele possa ser lido e interpretado pelo sistema corretamente. Dessa forma, é possível habilitar e configurar as opções necessárias para que o IPSec funcione adequadamente de acordo com as necessidades do usuário ou sistema.

![ipsec](https://github.com/marcuscanuto/Servidores/blob/main/ipsec.png)


adicione as configurações de vpn.
conn vpnteste
        authby=secret  
        auto=start  
        keyexchange=ikev2  
        left=100.100.210.239  
        right=100.100.210.238  
        type=transport  
        esp=aes256-sha2_256!  


![ipsec2](https://github.com/marcuscanuto/Servidores/blob/main/ipsec2.png)


Alguns dos parâmetros mais importantes na configuração do IPSec são "left", que recebe o endereço IP de origem, e "right", que recebe o endereço IP de destino. Além disso, é necessário editar o arquivo de autenticação "**/etc/ipsec.secrets**", que é onde a chave pré-compartilhada é definida para a autenticação. No exemplo dado, o comando "100.100.210.239 100.100.210.238 PSK 'teste'" foi utilizado para definir a autenticação com a senha "teste". É importante lembrar que a chave pré-compartilhada deve ser mantida em segredo, e deve ser forte o suficiente para garantir a segurança da conexão.


![ipsec3](https://github.com/marcuscanuto/Servidores/blob/main/ipsec3.png)

# 

Para realizar o teste  utilize o comando `ping endereço ip` e verifique se tudo ocorre bem. 