# Projeto de gestão de usuários 
## Node Express + Sequelize

### Funcionalidades
Bem-vindo ao projeto de gestão de usuários! 

Aqui você encontra funcionalidades como:
- Cadastro de usuários
- Cadastro de endereços do usuário
- Listagem geral dos usuários
- Visualização de usuários e seus endereços
- Edição de usuários
- Edição de endereços
- Remoção de usuários

### Tecnologias
API desenvolvida com:

Linguagens:
- JavaScript (_NodeJS engine_)
- SQL

Bibliotecas:
- Express (Gerenciamento de requisições HTTP)
- Handlebars (Renderização de templates/layouts)
- Sequelizer (Comunicação com o banco de dados)
- Nodemon - _dev_ (Atualização em tempo real)
- Dotenv - _dev_ (Uso de variáveis de ambiente)

Bancos de dados
- MySQL

Versionamento
- Git e Github

### Rodando o projeto 
1. Clonar o repositório
```cmd
git clone https://github.com/Davipiassi/nodesequelize.git
```

2. Entrar na pasta do projeto
```cmd
cd nodesequelize
```
3. Instalar dependências
```cmd
npm install
```

4. Adicionar variáveis de ambiente de acordo com o arquivo `.env.example`

5. Executar o projeto com
```cmd
npm start
```

### Desafios encontrados 
#### Conexão com banco de dados remoto
**Problema:** Não conseguir conectar ao banco remoto apenas com as informações que já estavam preenchidas no passo a passo. Tive dificuldade em identificar no Aiven qual informação deveria ser preenchida em cada parte do objeto de conexão no `conn.js`

**Solução:** Para conectar a um servidor remoto, foi necessário identificar, no meu caso usando o aiven, qual informação representava qual parte do objeto preenchido no `conn.js` por meio de pesquisas nas documentações do Aiven e do Sequelize. Além disso, adicionei a propriedade port, que não é a padrão no Aiven. 

#### Bug com formatDate
**Problema:** O código não rodava corretamente ao entrar na tela de detalhes do usuário, por conta de uma variável ausente.

**Solução:** Remover a variável, já que ela não era enviada na requisição e a data já aparecia formatada da forma que eu desejava na interface, resultando em um código mais simples e sem erros.

#### Vírgula extra
**Problema:** Me incomodou, nos endereços, uma vírgula extra no final de uma linha.

**Solução:** Identificar em que arquivo aquilo era renderizado (`userview.handlebars`) e remover a vírgula extra