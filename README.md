\# WordPress



Projeto desenvolvido no âmbito da Ficha Laboratorial nº 6.



\## Serviços



\- WordPress: http://localhost/

\- Administração: http://localhost/wp-admin

\- phpMyAdmin: http://localhost:8081/



\## Base de dados



\- Sistema: MySQL 5.7

\- Base de dados: wordpress



\## Estrutura



\- `docker-compose.yml` - configuração dos contentores.

\- `db/backup.sql` - cópia de segurança da base de dados.

\- `wp-content/` - temas, plugins e ficheiros do WordPress.



\## Execução



Para iniciar os serviços:



```bash

docker compose up -d

