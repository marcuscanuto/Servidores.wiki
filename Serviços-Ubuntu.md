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

