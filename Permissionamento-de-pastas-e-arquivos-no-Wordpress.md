## Arquivos

`cfind /path/to/wp-folder/ ­type f ! ­perm 644 ­exec ￼chmod 644 {} \;`

## Pastas

`find /path/to/wp-folder/ ­type d ! ­perm 755 ­exec ￼chmod 755 {} \;`

## Proprietário/grupo

Ficar atento se o usuário usado para acessar ao ftp é o mesmo ou do mesmo grupo que o do painel administrativo do wordpress, se não for, os arquivos do grupos diferentes não serão compartilhados ocorrendo dando erro grave de acesso aos mesmos.