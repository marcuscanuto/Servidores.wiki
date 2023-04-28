# Serviço SSH

No Linux, a maioria das configurações são armazenadas em arquivos de texto. Para configurar o serviço SSH, você pode acessar o arquivo de configuração sshd_config, que está localizado em `/etc/ssh/sshd_config.`

Para acessar esse arquivo, abra um terminal e digite o seguinte comando:
`sudo nano /etc/ssh/sshd_config`

Isso abrirá o arquivo sshd_config no editor de texto Nano com privilégios de administrador (devido ao comando sudo). A partir daqui, você pode fazer as alterações necessárias no arquivo, como mudar a porta padrão do SSH ou permitir o acesso somente a usuários específicos.

Após fazer as alterações, salve o arquivo pressionando as teclas Ctrl+O, seguido de Enter, e depois saia do editor de texto pressionando Ctrl+X. Lembre-se de reiniciar o serviço SSH para que as alterações entrem em vigor, digitando o seguinte comando:

`sudo systemctl restart ssh`

Isso deve recarregar as configurações do SSH e permitir que você se conecte ao servidor com as novas configurações.