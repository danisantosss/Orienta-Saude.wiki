# Decisões técnicas (ADRs)

Cada ADR (Architecture Decision Record) registra uma decisão, o contexto, as alternativas e as consequências. Status possíveis: **aceita**, **substituída**, **em revisão**.

| ADR | Decisão | Status |
|---|---|---|
| [001](#adr-001-monólito-em-camadas--spa) | Monólito em camadas (Spring Boot) + SPA React | aceita |
| [002](#adr-002-mysql-também-nos-testes-testcontainers) | MySQL 8 em produção e nos testes (Testcontainers) | aceita |
| [003](#adr-003-rag-com-embeddings-em-memória) | RAG com embeddings em memória e busca por palavras-chave como alternativa | aceita |
| [004](#adr-004-gemini-via-rest-com-modelos-configuráveis) | Gemini via REST, modelos configuráveis | aceita |
| [005](#adr-005-plano-gratuito-da-api-gemini) | Plano gratuito da API Gemini com dados anonimizados | aceita |
| [006](#adr-006-jwt-stateless) | JWT stateless de 24 h | aceita |
| [007](#adr-007-criptografia-em-repouso-na-aplicação) | Criptografia AES-256-GCM dos dados de saúde na aplicação | aceita |
| [008](#adr-008-azure-for-students-com-container-apps) | Azure for Students com Container Apps + MySQL Flexible | aceita |
| [009](#adr-009-observabilidade-com-actuator-prometheus-e-grafana) | Actuator + Micrometer + Prometheus + Grafana | aceita |
| [010](#adr-010-sonarcloud-com-quality-gate) | SonarCloud com quality gate no PR | aceita |
| [011](#adr-011-fluxo-de-branches-dev--main) | Branches `dev` (homologação) → `main` (produção) por PR | aceita |
| [012](#adr-012-application-insights-em-produção) | Application Insights com o agente Java em produção | aceita |
| [013](#adr-013-proteções-de-segurança-na-própria-aplicação) | Limite de requisições, bloqueio de login e auditoria na própria aplicação | aceita |
| [014](#adr-014-administrador-por-papel-e-só-dados-agregados) | Administrador por papel, com painel só de dados agregados | aceita |

Os ADRs 005 e 012 também estão completos no repositório, em [`documents/adr/`](https://github.com/danisantosss/Orienta-Saude/tree/main/documents/adr) (lá numerados 0001 e 0002).

---

## ADR 001: Monólito em camadas + SPA
- **Contexto:** projeto individual, prazo de um semestre, domínio pequeno (usuários e triagens).
- **Decisão:** um único backend Spring Boot em camadas (`controller` → `service` → `repository`) com módulos `ia/` e `rag/`, e uma SPA React separada.
- **Alternativas:** microsserviços (custo de operação alto para uma pessoa); renderização no servidor (menos interatividade na entrevista).
- **Consequências:** deploy e testes simples; se crescer, `ia/` e `rag/` são os primeiros candidatos a virar serviços.

## ADR 002: MySQL também nos testes (Testcontainers)
- **Contexto:** o RFC define MySQL; o Playbook veda banco em disco (H2/SQLite) como banco do projeto, e H2 se comporta diferente do MySQL.
- **Decisão:** testes de integração sobem um MySQL 8 real com Testcontainers, no CI e na máquina local.
- **Consequências:** testes mais fiéis à produção; precisa de Docker para rodar `mvn verify`.

## ADR 003: RAG com embeddings em memória
- **Contexto:** a base tem 19 documentos. Um banco vetorial seria desproporcional.
- **Decisão:** gerar os embeddings com `gemini-embedding-001` uma vez, guardar em memória e comparar por similaridade de cosseno (limiar 0,7, até 10 documentos). Se os embeddings falharem ou demorarem mais de 8 s, usar busca por palavras-chave.
- **Alternativas:** pgvector, Pinecone, Elasticsearch (infraestrutura extra); só palavras-chave (sem busca semântica).
- **Consequências:** busca semântica real sem infraestrutura nova; a triagem continua funcionando sem a API de embeddings.

## ADR 004: Gemini via REST com modelos configuráveis
- **Contexto:** o modelo `gemini-pro` previsto no RFC foi descontinuado. Modelos mudam rápido.
- **Decisão:** chamar a API REST diretamente pelo `GeminiClient` (sem SDK), com o nome dos modelos em configuração (`GEMINI_MODELO_TEXTO`, `GEMINI_MODELO_EMBEDDING`). Hoje: `gemini-3.5-flash-lite` e `gemini-embedding-001`.
- **Consequências:** trocar de modelo é só mudar uma variável; o cliente é fácil de simular nos testes.

## ADR 005: Plano gratuito da API Gemini
- **Contexto:** projeto sem orçamento tratando dados de saúde (dado sensível na LGPD). No plano gratuito o Google pode usar o conteúdo enviado.
- **Decisão:** usar o plano gratuito, enviando **só** idade, sintomas e respostas, com aviso na política de privacidade e consentimento no cadastro.
- **Documento completo:** [`documents/adr/0001-plano-gratuito-gemini.md`](https://github.com/danisantosss/Orienta-Saude/blob/main/documents/adr/0001-plano-gratuito-gemini.md).

## ADR 006: JWT stateless
- **Contexto:** API REST consumida por SPA, sem necessidade de sessão no servidor.
- **Decisão:** JWT assinado com HMAC-SHA (chave em `JWT_SECRET`) com validade de 24 h, enviado em `Authorization: Bearer` e guardado no `localStorage`.
- **Alternativas:** sessão com cookie (exige estado ou sessão compartilhada); cookie `HttpOnly` (mais seguro contra XSS, mais configuração de CSRF).
- **Consequências:** backend sem estado; o risco de XSS é reduzido porque o React escapa a saída por padrão e as entradas são sanitizadas. O nginx envia uma Content-Security-Policy que só permite scripts do próprio site, o que limita o estrago de um XSS.

## ADR 007: Criptografia em repouso na aplicação
- **Contexto:** sintomas e análises são dados sensíveis. Criptografia gerenciada do banco protege o disco, mas não quem tem acesso ao banco.
- **Decisão:** `AttributeConverter` JPA (`CriptografiaConverter`) que cifra os campos com AES-256-GCM (IV aleatório por valor, prefixo `enc:v1:`). Chave em `APP_CRIPTOGRAFIA_CHAVE`, guardada como secret na Azure.
- **Consequências:** quem lê o banco não vê os dados de saúde; não é possível filtrar por esses campos no SQL (os filtros usam nível e data, que não são cifrados).

## ADR 008: Azure for Students com Container Apps
- **Contexto:** o Playbook veda Vercel, Netlify, Render, Firebase e deploy por SSH/FTP. Precisa ser gratuito.
- **Decisão:** Azure Container Apps (frontend e backend em contêineres, HTTPS automático, escala até zero) + Azure Database for MySQL Flexible Server B1ms, região `mexicocentral` (permitida pela assinatura e com MySQL Flexible disponível; `brazilsouth` não oferecia o serviço para a conta de estudante). Imagens no GitHub Container Registry.
- **Alternativas:** AWS (load balancer e banco cobrados fora do período grátis); VM própria (exigiria SSH).
- **Consequências:** custo zero dentro do crédito de estudante; primeiro acesso lento por causa da escala até zero; dados armazenados no México, informado na política de privacidade.

## ADR 009: Observabilidade com Actuator, Prometheus e Grafana
- **Decisão:** Spring Boot Actuator + Micrometer expõem `/actuator/health` e `/actuator/prometheus`; Prometheus coleta e Grafana mostra os painéis. Ferramentas marcadas como preferidas pelo Playbook.
- **Consequências:** no Docker Compose local já funciona; ver [[Monitoramento|Monitoramento]] para os ambientes na Azure.

## ADR 010: SonarCloud com quality gate
- **Decisão:** análise do SonarCloud em todo PR para `main`; o PR só passa com o quality gate verde (bugs, vulnerabilidades, cobertura e duplicação).
- **Consequências:** como o plano gratuito não lê o gate em outras branches, a análise roda só nos PRs; o job imprime os apontamentos no log quando o gate falha.

## ADR 011: Fluxo de branches dev → main
- **Decisão:** o desenvolvimento acontece em `dev`, que publica em homologação; a `main` só recebe código por PR revisado, e cada merge publica em produção e cria uma release `vX.Y.Z`.
- **Consequências:** dois ambientes reais; a revisão dos colegas acontece no PR, antes de chegar à produção.

## ADR 012: Application Insights em produção
- **Contexto:** Prometheus e Grafana só rodavam no Docker Compose local. Na Azure o backend é interno e escala até zero, e não havia painel nem alerta.
- **Decisão:** Application Insights (no mesmo Log Analytics do ambiente) com o agente Java, que só liga quando existe `APPLICATIONINSIGHTS_CONNECTION_STRING`. Três alertas por e-mail em produção.
- **Alternativas:** Prometheus + Grafana como Container Apps (sempre ligados, gastam o crédito); Grafana Cloud (precisa de um coletor dentro da Azure e tira os dados de lá).
- **Documento completo:** [`documents/adr/0002-monitoramento-application-insights.md`](https://github.com/danisantosss/Orienta-Saude/blob/main/documents/adr/0002-monitoramento-application-insights.md).

## ADR 013: Proteções de segurança na própria aplicação
- **Contexto:** o login aceitava tentativas sem limite e não havia registro persistente de eventos de segurança.
- **Decisão:** filtro `LimiteRequisicoesFilter` (100 requisições por minuto por IP, janela fixa, resposta 429), `BloqueioLoginService` (5 falhas seguidas bloqueiam o IP por 15 minutos) e tabela `logs_auditoria` gravada pelo `AuditoriaService` em transação própria (`REQUIRES_NEW`), para o registro ficar mesmo quando a operação principal falha. O IP real vem dos cabeçalhos `X-Forwarded-*` (`forward-headers-strategy: framework`).
- **Alternativas:** limite no gateway da Azure (não existe no plano usado) ou Redis para os contadores (mais uma peça para uma única réplica).
- **Consequências:** os contadores ficam em memória, o que basta com no máximo 1 réplica; com mais réplicas, cada uma contaria separado e seria preciso um armazenamento compartilhado.

## ADR 014: Administrador por papel e só dados agregados
- **Contexto:** a RFC prevê diferenciar usuário comum e administrador, mas o administrador não deve ver dados de saúde de ninguém.
- **Decisão:** campo `papel` (`USUARIO` ou `ADMIN`) na tabela `usuarios`. O papel ADMIN é dado pela variável `APP_ADMIN_EMAILS` ao subir a aplicação (ou direto no banco), nunca pelo cadastro público. O painel `/admin` mostra só números: triagens por dia ou mês, distribuição por nível de urgência e taxa de encerramento antecipado.
- **Alternativas:** uma tabela `administrador` separada, como no DER original da RFC (duplicaria login e senha); tela de gestão de usuários (exporia dados pessoais sem necessidade).
- **Consequências:** atende à minimização da LGPD; o administrador não consegue abrir triagens individuais.

