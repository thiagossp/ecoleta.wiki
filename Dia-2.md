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
- [KNEX.js](http://knexjs.org/)
- [Sqlite3](https://www.npmjs.com/package/sqlite3)
- [CORS](https://www.npmjs.com/package/cors)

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
## Migration:
Utilizado para criar o banco e as tabelas
1. Instalar o KNEX.js
2. Instalar o Sqlite3
3. Criar o arquivo de conexão do KNEX ([connection.ts](https://github.com/thiagossp/ecoleta/blob/master/server/src/database/connection.ts))
4. Criar os arquivos de migration ([migrations](https://github.com/thiagossp/ecoleta/tree/master/server/src/database/migrations))  
**OBS**: A migração é feita na ordem dos arquivos, portanto é necessário nomear de forma a deixa-los na ordem correta
5. Criar o arquivo de configuração do KNEX ([knexfile.ts](https://github.com/thiagossp/ecoleta/blob/master/server/knexfile.ts))
6. Adicionar o comando do knex (`"knex --knexfile knexfile.ts migrate:latest"`) aos scripts do `package.json` e executar no terminal `npm run knex:seed`
## Seeds:
Utilizado para popular as tabelas
1. Criar os arquivos de seed ([seeds](https://github.com/thiagossp/ecoleta/tree/master/server/src/database/seeds))
2. Adicionar a chave de seeds (`seeds: { directory: path.resolve(__dirname, 'src', 'database', 'seeds')`) no arquivo `knexfile.ts`
3. Adicionar o comando do knex (´"knex:seed": "knex --knexfile knexfile.ts seed:run"´) aos scripts do `package.json` e executar no terminal `npm run knex:seed`

# Funcionalidades
1. Listar os itens de coleta;
2. Cadastrar pontos de coleta;
3. Listar os pontos de coleta (com filtro por estado, cidade e itens);
4. Listar um ponto de coleta específico (detalhamento);

