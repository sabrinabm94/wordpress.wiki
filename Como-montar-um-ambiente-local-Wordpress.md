# Como montar ambiente Wordpress local

## 1: Instalar Xampp

Com o Xampp você vai criar um ambiente na sua máquina com todos os requisitos necessários para rodar projetos em php.
<img width="662" alt="Captura_de_Tela_2022-06-30_as_09 06 43" src="https://github.com/sabrinabm94/wordpress/assets/17547039/97453b92-f833-47cd-bf57-f90b3317da37">


### [Download](https://www.apachefriends.org/pt_br/index.html)

## 2: Inicializar o Xampp

Após a instalação inicialize o Xampp conforme indicado na imagem.

![Captura_de_Tela_2022-06-30_as_09.06.43.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/347f9e9a-57be-4267-9288-49c6436447fb/Captura_de_Tela_2022-06-30_as_09.06.43.png)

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

![Captura_de_Tela_2022-06-30_as_09.10.51.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e193807d-2b44-4b23-8eca-c2d6dc1d37b2/Captura_de_Tela_2022-06-30_as_09.10.51.png)

![Captura de Tela 2022-08-16 às 10.54.14.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4df37cc6-cb2c-4cf1-8891-3bd5f965f311/Captura_de_Tela_2022-08-16_as_10.54.14.png)

## 5: Importe o banco de dados de teste

Faça a importação do banco de dados de teste conforme a seguir.

[[novo_blog_09_08_2022.sql](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/53c66488-0ea1-4522-bf1c-130321dcddd2/novo_blog_09_08_2022.sql)](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/53c66488-0ea1-4522-bf1c-130321dcddd2/novo_blog_09_08_2022.sql)

![Captura_de_Tela_2022-06-30_as_09.49.05.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/06d1982b-7c19-4576-a56b-34c8b0d7912d/Captura_de_Tela_2022-06-30_as_09.49.05.png)

![Captura_de_Tela_2022-06-30_as_09.49.25.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/4082163c-d509-4c18-86cc-89b52eebedf6/Captura_de_Tela_2022-06-30_as_09.49.25.png)

![Captura_de_Tela_2022-06-30_as_09.49.36.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/76c87815-4ba7-48c0-8686-1a4209bd86cd/Captura_de_Tela_2022-06-30_as_09.49.36.png)

## 5.1 troca de urls

[[replace_wp_urls_db.sql](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e5cd6ef7-05f5-45cc-8c8f-6bd2ba4503a2/replace_wp_urls_db.sql)](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/e5cd6ef7-05f5-45cc-8c8f-6bd2ba4503a2/replace_wp_urls_db.sql)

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


## 11: Baixe os plugins

Lista de plugins necessários para o funcionamento do projeto.

Estes podem ser instalados via painel admin do Wordpress ou baixados manualmente e adicionados na pasta `.../xampp/htdocs/projeto/wp-content/plugins/`

- **[[Advanced Custom Fields](https://br.wordpress.org/plugins/advanced-custom-fields/)](https://br.wordpress.org/plugins/advanced-custom-fields/)**
- **[[Google Tag Manager for Wordpress](https://br.wordpress.org/plugins/duracelltomi-google-tag-manager/)](https://br.wordpress.org/plugins/duracelltomi-google-tag-manager/)**
- **[[Loco Translate](https://br.wordpress.org/plugins/loco-translate/)](https://br.wordpress.org/plugins/loco-translate/)**
- **[[Menu Image](https://br.wordpress.org/plugins/menu-image/)](https://br.wordpress.org/plugins/menu-image/)**
- **[[Ninja Forms](https://br.wordpress.org/plugins/ninja-forms/)](https://br.wordpress.org/plugins/ninja-forms/)**
- **[[Ultimate Social Media PLUS](https://br.wordpress.org/plugins/ultimate-social-media-plus/)](https://br.wordpress.org/plugins/ultimate-social-media-plus/)**
- **[[Web Stories](https://br.wordpress.org/plugins/web-stories/)](https://br.wordpress.org/plugins/web-stories/)**
- **[[Wp Ultimate Review](https://br.wordpress.org/plugins/wp-ultimate-review/)](https://br.wordpress.org/plugins/wp-ultimate-review/)**
- **[[Yoast SEO](https://br.wordpress.org/plugins/wordpress-seo/)](https://br.wordpress.org/plugins/wordpress-seo/)**
- [[All in one wp security](https://wordpress.org/plugins/all-in-one-wp-security-and-firewall/)](https://wordpress.org/plugins/all-in-one-wp-security-and-firewall/)