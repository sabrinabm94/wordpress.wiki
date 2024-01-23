# Docker
O Docker é uma plataforma de virtualização de contêineres que revolucionou a forma como as aplicações são empacotadas, distribuídas e executadas. Ele permite que desenvolvedores criem ambientes isolados, chamados de contêineres, nos quais as aplicações e suas dependências são empacotadas de forma eficiente. Esses contêineres são leves, portáteis e consistentes, garantindo que uma aplicação funcionará da mesma maneira, independentemente do ambiente em que for executada. O Docker simplifica o desenvolvimento, o teste e a implantação de aplicações, tornando todo o processo mais ágil e confiável. Além disso, ele é amplamente utilizado em ambientes de produção, permitindo a escalabilidade e o gerenciamento eficiente de aplicações em servidores, data centers e ambientes de nuvem.

# Docker x Wordpress
O Docker é uma escolha popular para executar o WordPress devido à sua capacidade de criar ambientes isolados e replicáveis. Com o Docker, é possível empacotar o WordPress juntamente com todas as suas dependências, como PHP, MySQL e servidores da web, em um contêiner. Isso torna a implantação e o gerenciamento do WordPress mais simples e consistente, independentemente do ambiente em que você deseja executá-lo. Além disso, o Docker facilita a escalabilidade, permitindo que você dimensione facilmente sua instância do WordPress para atender a picos de tráfego. Isso faz com que a combinação entre Docker e WordPress seja uma solução eficaz para desenvolvedores e administradores que desejam simplificar o processo de implantação e gerenciamento de sites baseados no WordPress.

## Requisitos
[Docker](https://www.docker.com/): Sistema de contâineres usado para rodar a aplicação localmente e em deploy.

1 - baixar o repositório do projeto

2 - renomear .envs.sample para .envs

## Setup inicial com Docker
### Instalação e configuração do banco de dados

docker compose up db -d

docker exec -i `wordpress`-db sh -c 'exec mysql --user=root --password=root `wordpress`' < ./`database`.sql

### Instalação dos plugins
Macbook, Linux e Windows


## Desenvolvimento
`docker compose down`
`docker compose up`

Links de acesso local
[Home](http://localhost:4000/)

[Acesso do painel administrativo](http://localhost:4000/wp-admin)