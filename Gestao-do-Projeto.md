# Gestão do projeto

## Método
Projeto individual, organizado por entregas: cada conjunto de funcionalidades é desenvolvido na branch `dev`, conferido em homologação e levado para a `main` por um pull request, que os colegas do squad revisam (ver [[ADR 011|Decisoes-Tecnicas]]). Cada merge na `main` publica em produção e gera uma release.

## Entregas já feitas (pull requests)
| Entrega | PR |
|---|---|
| Estrutura inicial, entidades, cadastro e login JWT | #1–#4 |
| Telas de autenticação no frontend | #6 |
| DTOs e sanitização da triagem | #7 |
| Padronização de nomes (domínio em português) | #11 |
| CI com Testcontainers e SonarCloud | #12, #13 |
| Cliente Gemini e entrevista adaptativa | #14 |
| Início, mensagens e encerramento da triagem | #15 |
| RAG, análise final, telas de triagem e resultado | #16 |
| Docker e deploy contínuo na Azure | #17 |
| Histórico de triagens | #18 |
| Identidade visual do frontend | #19 |
| README, imagens do RFC e fontes do RAG | #20 |
| Licença MIT e LGPD | #21 |
| Monitoramento em produção (Application Insights e alertas) | #41 |
| Auditoria, limite de requisições, bloqueio de login, CORS e painel administrativo | #42 |
| Ilustrações novas nas telas | #43 |

## Revisão por pares
Os colegas do squad revisam os PRs para `main`. As sugestões aceitas são corrigidas no próprio PR ou entram no PR seguinte; o histórico fica nos comentários de revisão de cada PR.

| Revisor | PRs revisados |
|---|---|
| Francisco Costa (@Franciscocosta10) | #4, #5, #11, #13, #16, #20, #21, #41 |
| Gustavo Paluski (@Gustavsonpy) | #2, #14, #17, #18, #19 |
| Guilherme Mafra Paluski (@guilhermepaluski) | #3, #12, #15 |

Os PRs #42 e #43 foram mesclados sem revisão.
