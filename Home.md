Welcome to the biko wiki!

## Instalação
```
git clone https://github.com/Quijaua/biko.git
cd biko
composer install
cp .env.example .env
php artisan key:generate
```

Insira as informações do banco de dados (nome do banco, usuário esenha) no arquivo .env e execute os comandos
```
php artisan migrate
php artisan storage:link
```
