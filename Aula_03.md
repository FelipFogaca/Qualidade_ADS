**BDD - Sistema Web de Usuários (CRUD + Login)**

BDD (Behavior Driven Development) - para as funcionalidades de Cadastro, Consulta, Alteração, Exclusão de Usuários e Login de um sistema web.

***
**Funcionalidade:** Cadastro de Usuários
**Cenário:** Cadastrar usuário com sucesso

Dado que o administrador está na tela de cadastro de usuários

**Quando** informar:

- Nome: Felipe
- E-mail: felipe@email.com
- Senha: 123456

**E** clicar em **Salvar**
**Então** o sistema deve cadastrar o usuário
**E** exibir a mensagem:

_Usuário cadastrado com sucesso_

***

**Cenário:** Cadastrar usuário com e-mail já existente

**Dado** que existe um usuário cadastrado com o e-mail felipe@email.com  
**Quando** tentar cadastrar outro usuário utilizando o mesmo e-mail  
**Então** o sistema deve impedir o cadastro
**E** exibir a mensagem:

_E-mail já cadastrado_

***

**Cenário:** Cadastrar usuário com campos obrigatórios vazios

**Dado** que o administrador está na tela de cadastro  
**Quando** deixar os campos obrigatórios vazios  
**E** clicar em **Salvar**  
**Então** o sistema deve impedir o cadastro  
**E** exibir a mensagem:  

_Preencha os campos obrigatórios_

***

**Funcionalidade:** Consulta de Usuários

**Cenário:** Listar usuários cadastrados

**Dado** que existem usuários cadastrados no sistema  
**Quando** acessar a tela de usuários  
**Então** o sistema deve exibir a lista completa de usuários cadastrados

***

**Cenário:** Pesquisar usuário por nome  
**Dado** que existe um usuário chamado "Felipe"  
**Quando** pesquisar por "Felipe"  
**Então** o sistema deve exibir o usuário correspondente

***

**Cenário:** Nenhum usuário encontrado

**Dado** que não existe usuário com o nome pesquisado  
**Quando** realizar a pesquisa  
**Então** o sistema deve informar:

_Nenhum usuário encontrado_

***

**Funcionalidade:** Atualização de Usuários

**Cenário** Alterar dados de usuário

**Dado** que existe um usuário cadastrado  
**E** o administrador está na tela de edição  
**Quando** alterar o nome para "João da Silva"  
**E** clicar em **Salvar**  
**Então** o sistema deve atualizar os dados do usuário  
**E** exibir a mensagem:  

_Usuário atualizado com sucesso_

***

**Cenário:** Alterar usuário utilizando e-mail já cadastrado

**Dado** que existem dois usuários cadastrados  
**Quando** alterar o e-mail de um usuário para um e-mail já utilizado por outro  
**Então** o sistema deve impedir a alteração  
**E** exibir a mensagem:  

_E-mail já cadastrado_

***

**Funcionalidade:** Exclusão de Usuários

**Cenário:** Excluir usuário

**Dado** que existe um usuário cadastrado  
**Quando** selecionar a opção **Excluir**  
**E** confirmar a operação  
**Então** o sistema deve remover o usuário da base de dados  
**E** exibir a mensagem:  

_Usuário excluído com sucesso_

***

**Cenário:** Cancelar exclusão

**Dado** que existe um usuário cadastrado  
**Quando** selecionar a opção **Excluir**  
**E** cancelar a confirmação  
**Então** o sistema não deve excluir o usuário

***

**Funcionalidade:** Login

**Cenário:** Login com sucesso

**Dado** que existe um usuário cadastrado  
**Quando** informar:

- E-mail: felipe@email.com
- Senha: 123456

**E** clicar em **Entrar**  
**Então** o sistema deve autenticar o usuário  
**E** redirecionar para a página inicial

***

**Cenário:** Login com senha inválida

**Dado** que existe um usuário cadastrado  
**Quando** informar uma senha incorreta  
**E** clicar em **Entrar**  
**Então** o sistema deve negar o acesso  
**E** exibir a mensagem:  

_Usuário ou senha inválidos_

***

**Cenário:** Login com usuário inexistente

**Dado** que não existe usuário cadastrado com o e-mail informado  
**Quando** tentar realizar o login  
**Então** o sistema deve negar o acesso  
**E** exibir a mensagem:  

_Usuário ou senha inválidos_

***

**Cenário:** Login com campos vazios

**Dado** que o usuário está na tela de login  
**Quando** deixar os campos obrigatórios vazios  
**E** clicar em **Entrar**  
**Então** o sistema deve impedir a autenticação  
**E** exibir a mensagem:  

_Preencha os campos obrigatórios_

***

**Funcionalidade:** Logout

**Cenário:** Encerrar sessão

**Dado** que o usuário está autenticado  
**Quando** clicar em **Sair**  
**Então** o sistema deve encerrar a sessão  
**E** redirecionar para a tela de login

***

**Critérios de Aceitação**

- O sistema deve validar campos obrigatórios.
- O e-mail deve ser único para cada usuário.
- Senhas devem ser armazenadas de forma segura.
- Apenas usuários autenticados podem acessar áreas protegidas.
- O sistema deve exibir mensagens claras de sucesso e erro.
- Todas as operações de CRUD devem refletir imediatamente na listagem de usuários.
- O logout deve invalidar a sessão ativa do usuário.

***

**Fluxo Geral**

```text
Login
  ↓
Listagem de Usuários
  ↓
 ┌───────────────┬───────────────┬───────────────┐
 │   Cadastrar   │    Editar     │    Excluir    │
 └───────────────┴───────────────┴───────────────┘
  ↓
Atualização da Lista
  ↓
Logout
```
