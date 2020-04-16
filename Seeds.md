**php artisan migrate** - Roda apenas alterações estruturais. No começo do projeto, isso significa criar todas as tabelas.

**php artisan migrate:fresh --seed** - Apaga o banco, cria novamente e importa os dados do Seeder.

**php artisan db:seed** - Insere os dados com o seeder sem alterar a estrutura das tabelas.

Mais informações em
https://github.com/Quijaua/biko/pull/29/commits/bf0b792160c1cd8b36da8ffe281479ef97891234