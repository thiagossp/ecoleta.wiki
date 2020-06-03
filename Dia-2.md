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
