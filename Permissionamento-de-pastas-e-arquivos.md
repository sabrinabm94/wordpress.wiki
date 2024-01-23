Para checar as permissões de arquivos e pastas no Wordpress, é necessário ter acesso ao ambiente via ssh ou pelo ftp.

## Verificando permissões via ssh
Acesse o ambiente do projeto via SSH e execute os comandos abaixo na raiz do projeto.

### Arquivos

`cfind /path/to/wp-folder/ ­type f ! ­perm 644 ­exec ￼chmod 644 {} \;`

### Pastas

`find /path/to/wp-folder/ ­type d ! ­perm 755 ­exec ￼chmod 755 {} \;`

## Verificando permissões via ftp
Acesse o projeto via FTP e navegue pelas pastas e arquivos verificando as permissões.
![permisoes](https://github.com/sabrinabm94/wordpress/assets/17547039/857d9815-9d15-49eb-8e29-9adfce9828bd)

As permissões podem ser alteradas caso você tenha previlêgios em seu usuário para isso, clicando no arquivo ou pasta e selecionando `permissões de arquivo`.

![permisoes 2](https://github.com/sabrinabm94/wordpress/assets/17547039/f96e0fc4-823a-42ad-9f3a-626e963c2916)

![permissoes 3](https://github.com/sabrinabm94/wordpress/assets/17547039/2b81f76c-3d5e-401e-b5ad-0dfe4877c2f9)


## Proprietário/grupo

Ficar atento se o usuário usado para acessar ao ftp é o mesmo ou do mesmo grupo que o do painel administrativo do wordpress, se não for, os arquivos do grupos diferentes não serão compartilhados ocorrendo dando erro grave de acesso aos mesmos.