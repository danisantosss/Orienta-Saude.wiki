# CI/CD, ambientes e deploy

## Pipeline

```mermaid
flowchart LR
    subgraph PR["Pull request dev → main"]
        T1[Testes backend<br/>+ JaCoCo ≥ 75%] --> S[SonarCloud<br/>quality gate]
        T2[Lint, testes e build<br/>frontend ≥ 25%] --> S
    end
    D[push em dev] --> CI1[CI] --> IMG1[Imagens no GHCR] --> H[Homologação]
    M[merge na main] --> CI2[CI] --> IMG2[Imagens no GHCR] --> P[Produção] --> R[Tag + release vX.Y.Z]
```

| Workflow | Quando | O que faz |
|---|---|---|
| `ci.yml` | PR para `main` e chamado pelos deploys | Testes e cobertura do backend (Testcontainers MySQL), lint/testes/build do frontend, SonarCloud nos PRs |
| `deploy-homologacao.yml` | push em `dev` | CI, publica imagens e atualiza os Container Apps de homologação |
| `deploy-producao.yml` | push em `main` | CI, publica imagens, atualiza produção, cria tag e release |
| `deploy.yml` | reutilizável | Build das imagens, login na Azure por OIDC, atualização e teste de saúde |

## Ambientes
| Ambiente | Branch | Endereço |
|---|---|---|
| Homologação | `dev` | https://ca-orienta-frontend-homolog.gentlehill-9074b666.mexicocentral.azurecontainerapps.io |
| Produção | `main` | https://ca-orienta-frontend-prod.gentlehill-9074b666.mexicocentral.azurecontainerapps.io |

## Infraestrutura na Azure
- Grupo `rg-orienta-saude`, região `mexicocentral` (Azure for Students).
- Ambiente de Container Apps `cae-orienta-saude` com `ca-orienta-frontend-{homolog,prod}` (ingress externo) e `ca-orienta-backend-{homolog,prod}` (ingress interno), de 0 a 1 réplica.
- Azure Database for MySQL Flexible Server B1ms com os bancos `orienta_saude_homolog` e `orienta_saude_prod`.
- Segredos (chave do Gemini, JWT, chave de criptografia, senha do banco) como secrets dos Container Apps.
- GitHub Actions entra na Azure por **OIDC** com uma identidade gerenciada: nenhuma senha da Azure fica no GitHub.

A criação da infraestrutura do zero está em [`infra/azure/README.md`](https://github.com/danisantosss/Orienta-Saude/blob/main/infra/azure/README.md) (script `criar-infra.sh`, rodado no Azure Cloud Shell).

## Como publicar uma versão
1. Trabalhar em `dev` e conferir em homologação.
2. Abrir PR `dev` → `main`; esperar CI e SonarCloud verdes e a revisão aprovada.
3. Fazer o merge: o deploy de produção roda sozinho e cria a release.
4. Para escolher o número da versão (ex.: `v1.0.0`), rodar o workflow "Deploy produção" manualmente (*Actions → Deploy produção → Run workflow*) e informar a versão. Vazio, ele só incrementa o último número.

## Como voltar para a versão anterior (rollback)
Cada deploy publica as imagens com o hash do commit como tag (`ghcr.io/danisantosss/orienta-saude-backend:<sha>`), então as versões anteriores continuam disponíveis no registro.

1. **Volta rápida (minutos):** descobrir o commit da release boa em *Releases* e apontar os Container Apps para as imagens dele, no Azure Cloud Shell:
   ```bash
   SHA=<commit da release boa>
   az containerapp update -g rg-orienta-saude -n ca-orienta-backend-prod \
     --image ghcr.io/danisantosss/orienta-saude-backend:$SHA
   az containerapp update -g rg-orienta-saude -n ca-orienta-frontend-prod \
     --image ghcr.io/danisantosss/orienta-saude-frontend:$SHA
   ```
2. **Correção definitiva:** `git revert` do commit com problema em `dev`, conferir em homologação e levar para a `main` por PR. O deploy normal publica a versão corrigida e cria uma release nova.

O banco não volta junto: as tabelas são atualizadas pelo Hibernate (`ddl-auto: update`), que só acrescenta tabelas e colunas, nunca apaga. Por isso, em geral, uma versão anterior continua funcionando com o banco mais novo.

