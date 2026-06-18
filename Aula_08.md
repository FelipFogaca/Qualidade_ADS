# Análise de Risco

Atividade referente à apresentação **08 - Qualidade e Teste - Análise de Risco**, considerando os cenários reportados nas páginas **24 a 30**.

---

## 1. Risco: Interrupção temporária do serviço devido à manutenção programada

**Probabilidade:** B

**Impacto:** 2

**Matriz do Risco:** B2 - Muito Baixo

**Testes utilizados:** Teste de disponibilidade, Teste de recuperação (recovery testing), Teste de smoke pós-manutenção, Teste de regressão

**Estratégia de mitigação:** Planejar janelas de manutenção em horários de menor uso, comunicar os usuários com antecedência e executar um checklist de testes de smoke imediatamente após o retorno do serviço para garantir que todas as funcionalidades estejam operacionais.

**Tipos de Risco:**

**Técnico:** Risco de o sistema não retornar corretamente após a manutenção, com serviços ou integrações não reiniciados adequadamente.

**Humano:** Usuários podem tentar acessar o sistema durante a janela de manutenção sem terem sido notificados, gerando frustração.

**Negócio:** Dependendo do horário, pode impactar operações críticas de usuários ou clientes em fusos horários diferentes.

---

## 2. Risco: Vulnerabilidade de segurança descoberta em uma dependência de terceiros

**Probabilidade:** B

**Impacto:** 5

**Matriz do Risco:** B5 - Crítico

**Testes utilizados:** Teste de segurança (SAST/DAST), Teste de penetração (pentest), Auditoria de dependências (ex: `npm audit`, `OWASP Dependency-Check`), Teste de regressão após atualização da biblioteca

**Estratégia de mitigação:** Implementar monitoramento contínuo de vulnerabilidades em dependências (ex: Dependabot, Snyk), manter política de atualização regular de bibliotecas, realizar auditorias de segurança periódicas e estabelecer um plano de resposta a incidentes para aplicação emergencial de patches.

**Tipos de Risco:**

**Técnico:** Biblioteca desatualizada com CVE conhecido, ausência de varredura automatizada de dependências, falta de isolamento entre módulos críticos.

**Humano:** Time de desenvolvimento sem processo definido para monitorar e atualizar dependências com segurança.

**Negócio:** Vazamento de dados pode resultar em multas por violação da LGPD/GDPR, processos judiciais, perda de clientes e dano severo à reputação da empresa.

**Legal/Regulatório:** Obrigações legais de notificação de incidentes e possíveis sanções regulatórias.

---

## 3. Risco: Erro de interface do usuário causando confusão

**Probabilidade:** A

**Impacto:** 3

**Matriz do Risco:** A3 - Alto

**Testes utilizados:** Teste de usabilidade, Teste funcional, Teste de regressão visual, Teste exploratório, Teste de aceitação do usuário (UAT)

**Estratégia de mitigação:** Realizar testes de usabilidade com usuários reais antes de publicar alterações de interface, implementar feature flags para rollout gradual, coletar feedback contínuo via analytics e manter um processo de revisão de UX antes de cada release.

**Tipos de Risco:**

**Técnico:** Ausência de testes de regressão visual, falta de padronização de componentes de UI, inconsistência entre ambientes de homologação e produção.

**Humano:** Usuários interpretam incorretamente botões, mensagens ou fluxos devido à interface confusa, aumentando erros operacionais e chamados ao suporte.

**Negócio:** Queda na satisfação do usuário (NPS), aumento de custos com suporte, risco de abandono da plataforma por usuários menos experientes.

---

## 4. Risco: Falha no processo de backup de dados

**Probabilidade:** C

**Impacto:** 5

**Matriz do Risco:** C5 - Alto

**Testes utilizados:** Teste de recuperação de desastres (disaster recovery), Teste de integridade de backup, Teste de restauração (restore testing), Teste de carga no processo de backup, Monitoramento automatizado de jobs de backup

**Estratégia de mitigação:** Implementar rotinas automáticas de validação de backup com alertas em caso de falha, realizar testes periódicos de restauração para verificar a integridade dos dados, adotar estratégia de backup em múltiplos locais (regra 3-2-1) e documentar e testar o plano de recuperação de desastres regularmente.

**Tipos de Risco:**

**Técnico:** Falha silenciosa no job de backup sem alertas, falta de verificação de integridade dos arquivos gerados, ausência de redundância geográfica dos backups.

**Humano:** Ausência de responsável dedicado ao monitoramento de backups, falha em seguir procedimentos estabelecidos de verificação.

**Negócio:** Perda irreversível de dados de clientes, impacto financeiro direto, obrigação de notificação por LGPD/GDPR e risco de encerramento de contratos.

**Legal/Regulatório:** Violação de obrigações contratuais de disponibilidade e integridade de dados, possíveis multas regulatórias.

---

## 5. Risco: Ataque de phishing aos usuários do aplicativo

**Probabilidade:** A

**Impacto:** 4

**Matriz do Risco:** A4 - Crítico

**Testes utilizados:** Teste de segurança (simulação de phishing controlada), Teste de autenticação multifator (MFA), Teste de penetração (engenharia social), Auditoria de fluxos de autenticação, Teste de validação de e-mails e domínios legítimos (SPF, DKIM, DMARC)

**Estratégia de mitigação:** Implementar autenticação multifator (MFA) para todos os usuários, configurar corretamente os registros SPF, DKIM e DMARC para evitar spoofing de e-mail, criar canais de denúncia de e-mails suspeitos, realizar campanhas de conscientização de segurança para usuários e monitorar domínios similares ao da plataforma para identificação de sites falsos.

**Tipos de Risco:**

**Técnico:** Ausência de MFA, falta de configuração de segurança de e-mail (SPF/DKIM/DMARC), ausência de monitoramento de domínios fraudulentos similares ao da plataforma.

**Humano:** Usuários sem educação em segurança digital tendem a clicar em links falsos e fornecer credenciais sem verificar a autenticidade do site.

**Negócio:** Comprometimento de contas de usuários gera desconfiança na plataforma, possíveis fraudes financeiras, aumento de chamados de suporte e risco de repercussão negativa na mídia.

**Legal/Regulatório:** Dependendo da extensão do ataque e dos dados comprometidos, pode haver obrigação de notificação aos usuários e órgãos reguladores.

---

# Resumo Geral da Matriz de Risco

| Cenário | Probabilidade | Impacto | Matriz do Risco | Classificação |
|---|---:|---:|---|---|
| Interrupção temporária do serviço devido à manutenção programada | B | 2 | B2 | Muito Baixo |
| Vulnerabilidade de segurança em dependência de terceiros | B | 5 | B5 | Crítico |
| Erro de interface do usuário causando confusão | A | 3 | A3 | Alto |
| Falha no processo de backup de dados | C | 5 | C5 | Alto |
| Ataque de phishing aos usuários do aplicativo | A | 4 | A4 | Crítico |
