**Características de um Tester Ágil**

O modelo ágil transformou completamente o perfil do profissional de QA. No contexto ágil, o tester deixa de ser um "caçador de bugs" isolado e passa a integrar ativamente o time de desenvolvimento. Suas principais características são:  
- **Mentalidade preventiva:** Não se trata de encontrar bugs, mas de preveni-los. O tester ágil pensa na qualidade antes que os problemas apareçam.  
- **Colaborativo:** Faz parte do time, não trabalha separado. A qualidade passa a ser responsabilidade de todos, não só do tester.  
- **Comunicativo:** Garante que as expectativas do cliente sejam claras desde a análise, evitando que requisitos ambíguos cheguem ao desenvolvimento.
- **Flexível:** Aceita novas ideias e mudanças, ao contrário do tester tradicional que resistia a alterações.
Multidisciplinar - possui habilidades técnicas, de negócio e de desenvolvimento de produto, indo muito além de "achar bugs".

O Teste Ágil aparece no desenvolvimento em todos os momentos, não apenas na fase de testes. O QA atua desde:

- **Análise:** Garante que as informações do cliente sejam passadas de forma clara, sem subentendidos, para que o time de desenvolvimento entenda exatamente o que construir.
- **Desenvolvimento:** Acompanha a construção do produto, orientando para que seja feito com o mínimo de falhas possíveis.
- **Testes:** Executa a verificação formal da qualidade.
- **Build/Deploy:** Acompanha a entrega.

O ponto central é que os testes deixam de ser uma fase isolada no final e passam a fazer parte de uma política de desenvolver um bom produto desde o início do projeto.
***
**Code Review quando faz sentido e quando não faz**

Code Review é a prática de revisão do código-fonte de uma aplicação, geralmente feita a cada commit ou pull request, com duração média de 15 minutos.

**Quando faz sentido**
- Aprimoramento técnico da equipe - ao revisar o código dos colegas, os desenvolvedores aprendem novas abordagens e boas práticas, elevando o nível técnico geral do time.
- Prevenção de erros antes que cheguem ao teste - detectar um problema no código durante o review é muito mais barato do que encontrá-lo em produção ou até na fase de testes. É alinhado com a mentalidade ágil de prevenir em vez de corrigir.
- Descentralização do conhecimento - evita que só uma pessoa conheça determinada parte do sistema ("bus factor"). O review faz com que mais pessoas tenham contexto sobre o código.
- Maior cooperação e criação de soluções alternativas - a discussão gerada pelo review frequentemente resulta em soluções melhores do que a original, algo que não aconteceria se o código fosse desenvolvido em silos.  

**Quando deixa de fazer sentido**
- Quando gera falsa sensação de segurança - a apresentação alerta explicitamente para isso. Um código pode passar pelo review sem que o revisor perceba erros lógicos ou de negócio, levando a equipe a acreditar que está tudo correto quando não está.
- Quando o time é muito pequeno e o prazo é crítico - em situações emergenciais, o tempo gasto no review pode ser um gargalo que impede entregas urgentes, especialmente quando há apenas um ou dois desenvolvedores.
- Quando não há critérios claros definidos - sem um padrão de qualidade estabelecido, o review vira uma discussão subjetiva de preferências pessoais (tabs vs. spaces, por exemplo), gerando atrito sem agregar valor real ao produto.  
***
O code review é uma das práticas mais valiosas no desenvolvimento ágil justamente porque se alinha ao princípio de que qualidade é responsabilidade do time, não de uma pessoa só. Entretanto, para funcionar bem, precisa de critérios objetivos e de uma cultura onde o feedback seja visto como melhoria, não como crítica pessoal.