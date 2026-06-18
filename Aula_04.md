**Qualidade e Teste de Software - Níveis, Tipos e Técnicas de Teste**

Resumo dos principais conceitos sobre Pirâmide de Testes, Níveis, Tipos e Técnicas de Teste de Software.

***

## Pirâmide de Testes

A pirâmide de testes organiza os testes em camadas, onde a base representa maior quantidade e menor custo, e o topo representa menor quantidade e maior custo:

- **Testes Unitários** (base) — maior quantidade, mais rápidos e baratos
- **Testes de Integração e Componente** (meio) — quantidade moderada
- **End to End / Testes Manuais** (topo) — menor quantidade, mais lentos e caros
- **Testes de Carga** — aplicados nas camadas superiores

Quanto mais alto na pirâmide, maior o custo e retrabalho, e menor a velocidade de execução.

***

## Níveis de Teste

**Nível:** Teste de Componente (Unitário)

Foca em componentes testáveis de forma isolada (também conhecido como teste de unidade ou módulo).

**Defeitos típicos:**
- Funcionalidade incorreta
- Problemas no fluxo de dados
- Código e lógica incorretos

**Exemplo:** Testar isoladamente uma função `calcular(num1, num2)` que retorna a soma de dois números.

***

**Nível:** Teste de Integração

Foca nas interações entre componentes ou sistemas.

**Defeitos típicos:**
- Dados incorretos, ausentes ou codificação incorreta
- Sequenciamento ou temporização incorretos de chamadas de interface
- Incompatibilidade de interface
- Falhas na comunicação entre componentes
- Suposições incorretas sobre significado, unidades ou limites dos dados transmitidos

**Exemplo:** Testar se o módulo de cadastro de usuário se comunica corretamente com o banco de dados ao salvar um novo registro.

***

**Nível:** Teste de Sistema

Foca no comportamento e capacidades de todo o sistema ou produto, considerando execuções de ponta a ponta e comportamentos não funcionais.

**Defeitos típicos:**
- Cálculos incorretos
- Comportamento funcional ou não funcional incorreto ou inesperado
- Controle e/ou fluxos de dados incorretos
- Falha na execução correta e completa de tarefas de ponta a ponta
- Falha em funcionar adequadamente no ambiente de produção

**Exemplo:** Testar o fluxo completo de Login → Listagem de Usuários → Cadastro → Logout em um sistema web.

***

**Nível:** Teste de Aceite

Foca no comportamento e capacidade de todo o sistema, verificando se atende aos requisitos de negócio e do usuário. Formas comuns:

- **Teste de aceite do usuário** — usuário simula uso real
- **Teste de aceite operacional** — time simula ambiente DevOps similar à produção
- **Teste de aceite contratual e regulatório** — verifica conformidade com contrato ou governo
- **Teste Alfa** — usuário testa em ambiente de desenvolvimento
- **Teste Beta** — usuário testa após o desenvolvimento, em ambiente similar à produção

**Defeitos típicos:**
- Fluxos de trabalho que não atendem aos requisitos de negócio ou do usuário
- Regras de negócio implementadas incorretamente
- Sistema não satisfaz requisitos contratuais ou regulatórios
- Falhas não funcionais como vulnerabilidades de segurança ou desempenho inadequado

**Exemplo:** Cliente final valida se o sistema de CRUD de usuários atende ao que foi contratado, aprovando ou reprovando antes do go-live.

## Tipos de Teste

_**Importante:**_ É possível executar qualquer um dos tipos de teste em qualquer nível de teste.



**Tipo:** Teste Funcional

Avalia as funções que o sistema deve executar.

**Exemplo:** Verificar se o botão "Salvar" no cadastro de usuário realmente salva os dados no banco.

***

**Tipo:** Teste Não Funcional

Avalia características de sistemas e softwares como usabilidade, eficiência de desempenho ou segurança.

**Exemplo:** Verificar se o sistema suporta 1000 usuários simultâneos sem queda de desempenho (teste de carga).

***

**Tipo:** Teste Caixa-Branca

Voltado para a cobertura de código — o testador conhece a estrutura interna do sistema.

**Exemplo:** Garantir que todos os caminhos de um `if/else` dentro da função de validação de login sejam executados durante os testes.

***

**Tipo:** Teste Relacionado à Mudança

Executado apenas quando são feitas alterações em um sistema, para confirmar se a mudança atende à demanda sem quebrar o que já funcionava.

**Exemplo:** Após corrigir um bug no módulo de exclusão de usuários, re-executar todos os testes de CRUD para garantir que nada foi quebrado (regressão).


## Técnicas de Teste



**Técnicas Caixa-Preta**

O testador não conhece o código interno — apenas entrada e saída.

***

**Técnica:** Particionamento de Equivalência

Divide os dados de entrada em grupos (partições) onde todos os valores de um mesmo grupo são tratados da mesma forma pelo sistema.

**Exemplo:** Para um campo que aceita números de 1 a 100:
- Partição 1: números abaixo de 1 (inválidos)
- Partição 2: números entre 1 e 100 (válidos)
- Partição 3: números acima de 100 (inválidos)

Testa-se um valor de cada partição, por exemplo: -5, 50, 150.

***

**Técnica:** Análise de Valor Limite

Testa os valores nos extremos das partições, pois erros tendem a ocorrer nas fronteiras.

**Exemplo:** Para um campo que aceita valores de 1 a 100, testar: 1, 2, 99 e 100.

 **Dica:** Pense no limite do `IF` — onde a condição muda de verdadeiro para falso.

***

**Técnica:** Teste de Tabela de Decisão

Cria uma tabela com combinações de condições e as ações esperadas para cada combinação.

**Exemplo:** Sistema que concede empréstimo para maiores de 18 anos com renda acima de R$ 1.000:

| Idade | Renda Mensal (R$) | Elegível para Empréstimo? |
|-------|-------------------|--------------------------|
| 16    | 600               | Não                      |
| 40    | 800               | Não                      |
| 17    | 2500              | Não                      |
| 20    | 2000              | Sim                      |

***

**Técnica:** Teste de Transição de Estado

Testa o comportamento do sistema quando ele passa de um estado para outro.

**Exemplo:** Em um sistema de controle de temperatura:
- **Aquecendo:** temperatura aumenta até X valor
- **Resfriando:** temperatura diminui até X valor
- **Neutro:** temperatura se mantém em X valor

***

**Técnica:** Teste de Caso de Uso

Cria casos de teste baseados em cenários de uso do sistema pelo usuário.

**Exemplo:** Para um sistema de login:
- Login bem-sucedido
- Login com senha incorreta
- Tentativa de login sem informar o nome de usuário

***

**Técnicas Caixa-Branca**

O testador conhece a estrutura interna do código.

***

**Técnica:** Teste e Cobertura de Instruções

Garante que cada linha de código seja executada pelo menos uma vez durante os testes.

**Exemplo:** Em uma função `calcular(num1, num2) { return num1 + num2 }`, garantir que a linha de retorno seja executada em pelo menos um caso de teste.

***

**Técnica:** Teste de Decisão e Cobertura

Garante que todas as decisões lógicas (`if`, `else`, `switch`) sejam testadas para as condições verdadeiras e falsas.

**Exemplo:** Em uma função `Adicionar(pessoa)` com validações `if(!pessoa)`, `else if(!pessoa.nome)`, `else if(!pessoa.email)`, testar cada caminho possível — passando objeto nulo, sem nome, sem e-mail e com todos os dados preenchidos.

***

**Técnica:** Valor da Instrução e Teste de Decisão

Combinação das duas anteriores: além de garantir que cada instrução seja executada, testa todas as condições possíveis dentro das decisões lógicas.

**Exemplo:** Testar a função `Adicionar(pessoa)` cobrindo: objeto nulo, campos individuais ausentes (nome, e-mail, senha) e objeto completo válido — garantindo cobertura total de instruções e decisões.

### Técnicas Baseadas na Experiência

Dependem do conhecimento e intuição do testador.

***

**Técnica:** Suposição de Erro

Com base em experiências anteriores, o testador antecipa onde erros podem ocorrer e projeta casos de teste para cobrir esses pontos.

**Exemplo:** Um testador experiente sabe que campos de e-mail costumam ter problemas com caracteres especiais, então testa entradas como `usuario@domínio.com` ou `usuario+tag@email.com`.

***

**Técnica:** Teste Exploratório

O testador explora o sistema sem um roteiro pré-definido, testando áreas e funcionalidades com base em intuição e conhecimento do sistema.

**Exemplo:** Após o desenvolvimento do módulo de exclusão de usuário, o testador navega livremente pela tela tentando combinações inesperadas — como excluir um usuário sem confirmação, ou excluir o próprio usuário logado.

***

**Técnica:** Teste Baseado em Lista de Verificação

O testador segue uma lista predefinida de itens a verificar, garantindo que aspectos críticos não sejam omitidos.

**Exemplo:** Checklist para o módulo de login:
- [ ] Campos obrigatórios validados
- [ ] Mensagem de erro para senha incorreta
- [ ] Redirecionamento correto após login
- [ ] Sessão encerrada após logout


## Curiosidade — Erro, Defeito e Falha

Não são a mesma coisa!

- **Erro (engano):** Erro humano que produz um resultado incorreto. *(Ex: desenvolvedor digitou `>` em vez de `>=` na condição)*
- **Defeito (bug):** Inconsistência no software — algo implementado de maneira incorreta. *(Ex: o código gerado pelo erro acima, presente no sistema)*
- **Falha (diferença):** Comportamento inesperado do software em execução. *(Ex: usuário com idade 18 sendo bloqueado pelo sistema por causa do bug acima)*



## Psicologia Humana e os Testes

**Viés de confirmação:** Como desenvolvedores acreditam ter feito um bom trabalho, aceitar informações opostas é conflitante. Isso dificulta a aceitação de defeitos encontrados durante os testes.

 *"É um traço humano comum culpar o portador de más notícias, e as informações produzidas pelos testes muitas vezes contêm más notícias."*  - ISTQB Syllabus

Por isso, é recomendado que o teste seja feito por uma pessoa diferente de quem desenvolveu, reduzindo o viés e aumentando a efetividade dos testes.


## Fluxo Geral de Níveis de Teste

```text
Teste de Componente (Unitário)
  ↓
Teste de Integração
  ↓
Teste de Sistema
  ↓
Teste de Aceite
  ↓
Produção
```
