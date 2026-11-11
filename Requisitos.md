# Requisitos e histórias de usuário

Os requisitos originais estão no [RFC, seção 2](https://github.com/danisantosss/Orienta-Saude/blob/main/documents/RFC.md#2-engenharia-de-requisitos). Esta página traz a situação de cada um na versão atual.

Legenda: ✅ implementado · 🟡 parcial · ⏳ planejado

## Histórias de usuário

| # | Como... | quero... | para... | Situação |
|---|---|---|---|---|
| US01 | visitante | criar uma conta aceitando a política de privacidade | usar a triagem e guardar meu histórico | ✅ |
| US02 | usuário | entrar com email e senha | acessar minhas triagens com segurança | ✅ |
| US03 | usuário | descrever meus sintomas com minhas palavras e informar minha idade | começar a triagem sem preencher formulários longos | ✅ |
| US04 | usuário | responder perguntas que se adaptam ao que eu já disse | que a análise considere o meu caso | ✅ |
| US05 | usuário | encerrar a entrevista antes do fim | receber a análise sem responder todas as perguntas | ✅ |
| US06 | usuário | ver o nível de urgência e o que fazer agora | decidir se vou ao pronto-socorro, marco consulta ou cuido em casa | ✅ |
| US07 | usuário | ver sinais de alerta e as fontes usadas | saber quando o quadro piora e confiar na orientação | ✅ |
| US08 | usuário | consultar minhas triagens anteriores com filtros de nível e data | acompanhar a evolução dos sintomas | ✅ |
| US09 | usuário | ver meus dados e excluir minha conta | exercer meus direitos da LGPD | ✅ |
| US10 | usuário | voltar e corrigir um sintoma que digitei errado | não ter que recomeçar a triagem | ⏳ |
| US11 | administrador | ver indicadores agregados e anônimos de uso | acompanhar o uso da plataforma | ✅ painel `/admin` |

## Requisitos funcionais

| Código | Requisito | Situação |
|---|---|---|
| RF01 | Informar sintomas por texto | ✅ 10 a 1000 caracteres |
| RF02 | Informar a idade | ✅ 1 a 120 anos |
| RF03 | Enviar os dados para análise | ✅ |
| RF04 | Validar as informações mínimas antes da análise | ✅ validação no frontend e no backend (Bean Validation) |
| RF05 | Recuperar conhecimento por RAG | ✅ 19 documentos de fontes oficiais, embeddings + palavras-chave |
| RF06 | IA generativa analisa sintomas + contexto recuperado | ✅ Gemini |
| RF07 | Apresentar possíveis condições | ✅ sempre como "possíveis", nunca como diagnóstico |
| RF08 | Nível de urgência em 4 níveis | ✅ LEVE, MODERADO, URGENTE, EMERGENCIA |
| RF09 | Orientações educativas | ✅ |
| RF10 | Pedir informações adicionais quando faltar dado | ✅ entrevista adaptativa (mínimo 2, máximo 10 perguntas) |

## Requisitos não funcionais

| Código | Requisito | Como é atendido |
|---|---|---|
| RNF01 | Resultado em tempo adequado | Timeout de 10 s por chamada ao Gemini; análise com até 2 novas tentativas, limite de 30 s |
| RNF02 | Vários usuários ao mesmo tempo | Backend stateless (JWT): para atender mais gente basta aumentar o número de réplicas no Container Apps (hoje 0 a 1, pelo limite do plano estudante) |
| RNF03 | Interface simples | Fluxo em 3 passos e linguagem leiga, ajustados com as respostas do formulário aplicado em 20/09/2026 |
| RNF04 | Responsivo | Layout testado em celular e desktop |
| RNF05 | Disponibilidade | Azure Container Apps com health check; deploy só após testes verdes |
| RNF06 | Proteção dos dados | JWT, BCrypt, AES-256-GCM em repouso, HTTPS, isolamento por usuário (ver [[Segurança e LGPD|Seguranca-e-LGPD]]) |
| RNF07–RNF10 | Stack definida no RFC | Java 17 + Spring Boot 3.3, React 18 + Vite + TypeScript, MySQL 8, API Gemini |

## Regras de negócio

| Código | Regra | Onde está no código |
|---|---|---|
| RN01 | Só usuários autenticados acessam o histórico | `SegurancaConfig` + `HistoricoService` (filtra pelo usuário do token) |
| RN02 | Urgência em 4 níveis | enum `NivelUrgencia` |
| RN03 | Sem diagnóstico definitivo | `ValidadorEtico` bloqueia frases como "você tem" e "diagnóstico confirmado" |
| RN04 | Só possíveis condições | prompt em `PromptBuilder` + `ValidadorEtico` |
| RN05 | Emergência recomenda atendimento imediato | texto de recomendação do nível EMERGENCIA, exibido em destaque |
| RN06/RN08 | Dados mínimos validados antes da análise | DTOs `IniciarTriagemRequest` e `EnviarMensagemRequest` |
| RN07 | Pedir mais informações se faltar confiança | `EntrevistaService` (continua perguntando até ter o suficiente ou chegar a 10) |
| RN09 | Nenhuma prescrição de medicamento | `ValidadorEtico` (lista de medicamentos e padrões de dose) |
| RN10 | Nome e email nunca vão para a IA | `PromptBuilder` (testado) |
| RN11 | Só contas com papel ADMIN veem o painel, e ele mostra apenas números agregados | `SegurancaConfig` (`/api/admin/**` exige ADMIN) + `IndicadoresService` |
