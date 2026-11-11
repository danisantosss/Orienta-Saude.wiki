# Orienta Saúde

Plataforma web de **triagem inicial de sintomas**. A pessoa descreve o que está sentindo, responde a uma entrevista adaptativa conduzida por IA generativa (Gemini) e recebe orientações educativas e uma estimativa do nível de urgência: **Leve, Moderado, Urgente ou Emergência**. As orientações se apoiam em uma base de fontes públicas de saúde (Ministério da Saúde, Fiocruz, OMS) recuperada por RAG.

> ⚠️ O Orienta Saúde **não faz diagnóstico** e **não substitui avaliação médica**. Em emergência, ligue 192 (SAMU).

| | |
|---|---|
| **Produção** | https://ca-orienta-frontend-prod.gentlehill-9074b666.mexicocentral.azurecontainerapps.io |
| **Homologação** | https://ca-orienta-frontend-homolog.gentlehill-9074b666.mexicocentral.azurecontainerapps.io |
| **Repositório** | https://github.com/danisantosss/Orienta-Saude |
| **RFC** | [documents/RFC.md](https://github.com/danisantosss/Orienta-Saude/blob/main/documents/RFC.md) |
| **Autor** | Daniel Douglas dos Santos (TCC, Universidade Católica de Santa Catarina) |
| **Licença** | MIT |

## Páginas

**Produto**
- [[Visão geral|Visao-Geral]]: problema, objetivos, público e escopo
- [[Requisitos e histórias de usuário|Requisitos]]
- [[Fluxos de negócio|Fluxos-de-Negocio]]
- [[Guia de uso|Guia-de-Uso]]

**Engenharia**
- [[Arquitetura (C4)|Arquitetura]]
- [[Modelo de dados|Modelo-de-Dados]]
- [[Pipeline de IA e RAG|Pipeline-de-IA-e-RAG]]
- [[Decisões técnicas (ADRs)|Decisoes-Tecnicas]]
- [[Segurança e LGPD|Seguranca-e-LGPD]]

**Operação**
- [[Executar localmente|Executar-Localmente]]
- [[CI/CD, ambientes e deploy|CI-CD-e-Deploy]]
- [[Testes e qualidade|Testes-e-Qualidade]]
- [[Monitoramento|Monitoramento]]

**Processo**
- [[Gestão do projeto|Gestao-do-Projeto]]: entregas e revisão por pares
