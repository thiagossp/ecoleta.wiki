# Conceitos:
## REST e os verbos HTTP
- GET: Buscar uma ou mais informações do back-end
- POST: Criar uma nova informação no back-end
- PUT: Atualizar uma informação existente no back-end
- DELETE: Remover uma informação do back-end

### Exemplos de rotas:
- POST: http://localhost:3333/users => Criar um usuário. As informações são enviadas no body da requisição
- GET:  http://localhost:3333/users => Listar todos os usuários
- GET:  http://localhost:3333/users/5 => Buscar o usuário com o ID 5

### Tipos de Parâmentros:
- Request Param: Parâmetros que vem na própria rota
- Query Param: Parâmetros que vem na própria rota, geralmente de forma opcional, utilizado para filtros e páginação (.../users?name=thiago)
- Request Body: Parâmetos para criação/atualização de informações

# Pacotes utilizados:
- [KNEX.js](http://knexjs.org/) => Query builder

# Banco de Dados:
No projeto será utilizado o banco relacional SQLite e o KNEX.js para realizar a conexão e as operações com o banco.
## Entidades:
- points (Pontos de coleta)
  - image
  - name
  - email
  - whatsapp
  - latitude
  - longitude
  - city
  - uf
- items (Itens  para coleta)
  - title
  - image
- point_items (Relacionamento N-N entre os pontos de coletas e o itens coletados)
  - point_id
  - item_id
## Etapas:
1. Instalar o KNEX.js
2. Instalar o Sqlite3
3. Criar o arquivos de conexão do KNEX (src/database/connection.ts)
4. Criar os arquivos de migration (src/database/migrations/*)  
**OBS**: A migração é feita na ordem dos arquivos, portanto é necessário nomear de forma a deixa-los na ordem correta
5. Criar o arquivo de configuração do KNEX (./knexfile.ts)
6. Executar o comando `npx knex migrate:latest --knexfile knexfile.ts migrate:latest`
