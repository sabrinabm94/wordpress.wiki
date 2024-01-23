# Como montar ambiente Wordpress local

## 1: Instalar Xampp

Com o Xampp você vai criar um ambiente na sua máquina com todos os requisitos necessários para rodar projetos em php.

### [Download](https://www.apachefriends.org/pt_br/index.html)

## 2: Inicializar o Xampp

Após a instalação inicialize o Xampp conforme indicado na imagem.

<img width="662" alt="Captura_de_Tela_2022-06-30_as_09 06 43" src="https://github.com/sabrinabm94/wordpress/assets/17547039/97453b92-f833-47cd-bf57-f90b3317da37">

## 3: Instalar o MySQL Workbench

Os projetos em Wordpress geralmente usam o MySQL, portanto o ideal é ter uma interface para facilitar a manipulação do banco.

Uma alternativa ao Workbench pode ser o Navcat, entanto este não é uma ferramenta gratuita.

### [Download](https://www.mysql.com/products/workbench/)

## 4: Configurar banco local no Workbench

Caso seja mantido as configurações padrões do Wordpress, a configuração do banco local seguirá a seguinte:

```jsx
User: root

Host: localhost

Porta: 3306

Senha: em branco
```

![mysql db](https://github.com/sabrinabm94/wordpress/assets/17547039/53b2aa3c-cefa-4d60-93c1-b81471131a09)

<img width="1087" alt="Captura de Tela 2022-08-16 às 10 54 14" src="https://github.com/sabrinabm94/wordpress/assets/17547039/5edb7458-3e86-4978-be41-373d4b2e23e8">

## 5: Importe o banco de dados de teste

Faça a importação do banco de dados de teste conforme a seguir.
![Captura_de_Tela_2022-06-30_as_09 49 05](https://github.com/sabrinabm94/wordpress/assets/17547039/59457a4f-dec2-419f-8763-bf5133d2d40a)

![Captura_de_Tela_2022-06-30_as_09 49 25](https://github.com/sabrinabm94/wordpress/assets/17547039/5bcab86b-ea79-43b1-b84e-b78e160d2820)


![Captura_de_Tela_2022-06-30_as_09 49 36](https://github.com/sabrinabm94/wordpress/assets/17547039/566e862d-bae8-4fec-a51f-1e6beb0bf520)

## 5.1 troca de urls
Rode o script abaixo substituindo o `database` pelo nome do seu banco, e `https://oldurl.com.br` pela url antiga e `https://newurl.com.br` pela url nova.

```sql
USE database;
SET SQL_SAFE_UPDATES = 0;
UPDATE wp_options SET option_value = replace(option_value, 'https://oldurl.com.br', 'https://newurl.com.br') 
WHERE option_name = 'home' OR option_name = 'siteurl';

UPDATE wp_posts SET guid = replace(guid, 'https://oldurl.com.br', 'https://newurl.com.br'); 
UPDATE wp_posts SET post_content = replace(post_content, 'https://oldurl.com.br', 'https://newurl.com.br'); 
UPDATE wp_postmeta SET meta_value = replace(meta_value,'https://oldurl.com.br', 'https://newurl.com.br');
UPDATE wp_options SET option_value = replace(option_value,'https://oldurl.com.br', 'https://newurl.com.br');

```


## 6: Baixe o Wordpress na sua máquina

Acesse o site do [Wordpress.org](http://wordpress.org/) e faça o [Download](https://wordpress.org/download/) da última versão do Wordpress

### [Download](https://wordpress.org/download/)

## 7: Configure o Wordpress

- Descompacte o Wordpress
- Renomear a pasta do Wordpress para projeto
- Adicione o conteúdo dentro do diretório htdocs do Xampp:

Linux: `/opt/lampp/htdocs`

Windows: `c/:xampp/htdocs`

Mac: `/applications/xampp/htdocs`

- Abra o arquivo wp-config.php no diretório `.../xampp/htdocs/projeto/wp-config.php`

E adicione as informações do banco configuradas nas linhas 23-32:

```php
// ** MySQL settings - You can get this info from your web host ** //
/** The name of the database for WordPress */
define( 'DB_NAME', 'projeto' );

/** MySQL database username */
define( 'DB_USER', 'root' );

/** MySQL database password */
define( 'DB_PASSWORD', '' );

/** MySQL hostname */
define( 'DB_HOST', '127.0.0.1' );
```

## 8: Configure o tema

- Faça o clone do repositório do seu projeto
- Adicione o tema em `.../xampp/htdocs/projeto/wp-content/themes/`
- Adicione a pasta languages em `.../xampp/htdocs/projeto/wp-content/`

## 9: Teste o ambiente local

Deverá ser aberto a home do blog, carregando todos os textos e imagens.

http://localhost/projeto/

## 10: Teste o painel de admin
Acesse o painel administrativo com os acessos do seu projeto.

http://localhost/projeto/wp-admin

http://localhost/projeto/acesso


## 11: Instalação de oplugins

Verifique os plugins essenciais para seu projeto e os instale via painel admin do Wordpress ou baixe manualmente seus artigos e os adicione na pasta `.../xampp/htdocs/projeto/wp-content/plugins/`