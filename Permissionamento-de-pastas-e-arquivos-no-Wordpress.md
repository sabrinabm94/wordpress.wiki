## Arquivos

`cfind /path/to/wp-folder/ ­type f ! ­perm 644 ­exec ￼chmod 644 {} \;`

## Pastas

`find /path/to/wp-folder/ ­type d ! ­perm 755 ­exec ￼chmod 755 {} \;`

## Proprietário/grupo

Ficar atento ao usuário usado para acessar ao ftp se é o mesmo do site