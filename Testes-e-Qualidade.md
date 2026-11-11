# Testes e qualidade

O projeto segue **TDD**: o teste de cada regra é escrito antes da implementação.

## Metas de cobertura
| Parte | Meta | Ferramenta | Onde é verificada |
|---|---|---|---|
| Backend | ≥ 75% de linhas | JaCoCo (`mvn verify` falha abaixo disso) | CI e SonarCloud |
| Frontend | ≥ 25% de linhas | Vitest + cobertura V8 | CI |

## Tipos de teste
- **Unitários (backend)**: serviços, `PromptBuilder` (nome e email nunca entram no prompt), `ValidadorEtico`, `Sanitizador`, `Criptografador`, similaridade de cosseno, busca por palavras-chave.
- **Integração (backend)**: controllers com MySQL real via Testcontainers, cobrindo autenticação, isolamento entre usuários (404), fluxo completo da triagem com o Gemini simulado, exclusão da conta.
- **Segurança da IA**: sintomas críticos (dor no peito, falta de ar) precisam resultar em EMERGÊNCIA com alerta em destaque.
- **Base de conhecimento**: todo documento tem fonte com URL `https` de domínio oficial.
- **Frontend**: páginas e hooks com Vitest + Testing Library (cadastro, login, triagem, resultado, histórico, perfil, política).

## Rodar
```bash
cd backend && mvn verify            # relatório: target/site/jacoco/index.html (precisa de Docker)
cd frontend && npm run lint && npm run test:coverage
```

## Análise estática
SonarCloud (organização `danisantosss`, projeto `danisantosss_Orienta-Saude`) analisa todo PR para `main`. O quality gate verifica novos bugs, vulnerabilidades, hotspots de segurança, cobertura e duplicação. ESLint roda no frontend.

## Revisão por pares
Os PRs para `main` são revisados por colegas do squad (lista de revisores em [[Gestão do projeto|Gestao-do-Projeto]]). Sugestões aceitas viram commits no próprio PR ou entram no PR seguinte.
