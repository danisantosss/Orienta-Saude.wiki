# Arquitetura (C4)

Monólito em camadas (Spring Boot) servindo uma API REST, consumida por uma SPA React. A decisão está no [[ADR 001|Decisoes-Tecnicas]].

## Nível 1: Contexto

![C4 nível 1](https://raw.githubusercontent.com/danisantosss/Orienta-Saude/main/images/C1.png)

_Imagem original da RFC (proposta). O que vale hoje é o diagrama ou a tabela logo abaixo._

```mermaid
flowchart LR
    U([Usuário]) -->|HTTPS| OS[Orienta Saúde]
    OS -->|REST, só idade/sintomas/respostas| G[API Gemini<br/>Google]
    OS -.->|fontes da base de conhecimento| MS[(Ministério da Saúde,<br/>Fiocruz, OMS)]
```

## Nível 2: Containers (como está em produção)

![C4 nível 2](https://raw.githubusercontent.com/danisantosss/Orienta-Saude/main/images/C2.png)

_Imagem original da RFC (proposta). O que vale hoje é o diagrama ou a tabela logo abaixo._

```mermaid
flowchart TB
    subgraph Azure["Azure (mexicocentral) · ambiente cae-orienta-saude"]
        FE["Frontend<br/>nginx + SPA React/Vite/TS<br/>ingress externo HTTPS"]
        BE["Backend<br/>Spring Boot 3.3 / Java 17<br/>ingress interno"]
        DB[("Azure Database for MySQL<br/>Flexible Server B1ms<br/>1 banco por ambiente")]
        AI["Application Insights<br/>+ Log Analytics"]
    end
    U([Navegador]) -->|HTTPS| FE
    FE -->|/api via proxy do nginx| BE
    BE -->|JDBC| DB
    BE -->|HTTPS| GEM[API Gemini]
    BE -.->|telemetria do agente Java| AI
    GH[GitHub Actions] -->|imagens no GHCR + OIDC| Azure
```

- O navegador só fala com o frontend. O nginx repassa `/api` para o backend, que **não é acessível pela internet**.
- Cada ambiente (homologação e produção) tem seu par de Container Apps e seu banco.

## Nível 3: Componentes do backend

![C4 nível 3](https://raw.githubusercontent.com/danisantosss/Orienta-Saude/main/images/C3.png)

_Imagem original da RFC (proposta). O que vale hoje é a tabela logo abaixo._

| Pacote | Responsabilidade | Classes principais |
|---|---|---|
| `controller/` | Rotas REST, validação de entrada | `AutenticacaoController`, `TriagemController`, `UsuarioController`, `AdminController` |
| `service/` | Regras de negócio e transações | `AutenticacaoService`, `TriagemService`, `EntrevistaService`, `AnaliseService`, `HistoricoService`, `UsuarioService`, `AuditoriaService`, `IndicadoresService` |
| `ia/` | Integração com o Gemini e ética das respostas | `GeminiClient`, `PromptBuilder`, `ValidadorEtico` |
| `rag/` | Base de conhecimento e busca | `BaseConhecimento`, `IndiceEmbeddings`, `BuscadorDocumentos`, `SimilaridadeCosseno`, `RagService` |
| `repository/` | Acesso a dados (Spring Data JPA) | `UsuarioRepository`, `SessaoTriagemRepository`, ... |
| `security/` | JWT, criptografia e proteções | `JwtTokenProvider`, `JwtAutenticacaoFilter`, `Criptografador`, `CriptografiaConverter`, `LimiteRequisicoesFilter`, `BloqueioLoginService` |
| `model/` | Entidades JPA e enums | `Usuario`, `SessaoTriagem`, `MensagemTriagem`, `ResultadoTriagem`, `LogAuditoria` |
| `exception/` | Erros de domínio e respostas padronizadas | `GlobalExceptionHandler` |
| `config/` | Configurações | `SegurancaConfig`, `CorsConfig`, `GeminiConfig`, `RagConfig`, `AdministradorInicial` |

Fluxo de uma requisição: `LimiteRequisicoesFilter` → `JwtAutenticacaoFilter` → `Controller` → `Service` → (`ia/`, `rag/`) → `Repository` → MySQL.

## Frontend

| Pasta | Conteúdo |
|---|---|
| `pages/` | Home, Login, Cadastro, Triagem, Resultado, Historico, Perfil, PoliticaPrivacidade, PainelAdmin |
| `components/` | Layout, Disclaimer, indicadores de carregamento, ícones |
| `api/` | Cliente Axios com o token JWT e funções por recurso |
| `context/` e `hooks/` | Estado de autenticação e lógica da triagem (ex.: `useTriagem`) |

## API REST

| Método | Rota | Descrição |
|---|---|---|
| POST | `/api/auth/registro` | Cadastro |
| POST | `/api/auth/login` | Login (retorna JWT) |
| POST | `/api/triagem/iniciar` | Inicia a triagem |
| POST | `/api/triagem/{id}/mensagem` | Responde a pergunta da entrevista |
| POST | `/api/triagem/{id}/encerrar` | Encerra a entrevista |
| POST | `/api/triagem/{id}/analisar` | Gera a análise final |
| GET | `/api/triagem/{id}/resultado` | Resultado de uma triagem |
| GET | `/api/triagem/historico` | Histórico com filtros e paginação |
| GET | `/api/usuario/perfil` | Dados da conta |
| DELETE | `/api/usuario/conta` | Exclui a conta e todos os dados |
| GET | `/api/admin/indicadores` | Indicadores agregados do painel (só ADMIN) |
| GET | `/actuator/health`, `/actuator/prometheus` | Saúde e métricas |
