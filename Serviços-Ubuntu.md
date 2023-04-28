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


![apache]()
# Serviço Web - Apache

O serviço Apache é um software de servidor web gratuito e de código aberto que permite a publicação de conteúdo na internet. Ele suporta diversas linguagens de programação, incluindo PHP, Python e Perl, e é altamente configurável, permitindo ajustes para atender às necessidades específicas de cada projeto. O Apache é amplamente utilizado em todo o mundo por empresas, organizações e indivíduos para hospedar sites e aplicativos web, e é considerado um dos servidores web mais confiáveis e seguros disponíveis.

### Como baixar e instalar o apache

Para instalar o Apache, vamos executar o comando `apt install apache2 apache2-doc` como usuário root. Esse comando baixará e instalará o servidor web Apache juntamente com a sua documentação. Certifique-se de estar logado como root antes de executar esse comando.

![apache1]()





