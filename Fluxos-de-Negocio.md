# Fluxos de negócio

O sistema tem quatro fluxos de negócio completos (triagem, histórico, privacidade e painel administrativo), além do fluxo de conta e autenticação. Os diagramas de atividade e sequência originais estão no [RFC, seção 3](https://github.com/danisantosss/Orienta-Saude/blob/main/documents/RFC.md#3-fluxos-e-comportamento-do-sistema).

## 1. Conta e autenticação

```mermaid
sequenceDiagram
    actor U as Usuário
    participant F as Frontend
    participant A as API
    participant DB as MySQL
    U->>F: Preenche nome, email, senha e aceita a política
    F->>A: POST /api/auth/registro
    A->>A: Valida dados, email único, gera hash BCrypt
    A->>DB: Grava usuário com data e versão do consentimento
    A-->>F: 201 + JWT (24 h)
    U->>F: Login
    F->>A: POST /api/auth/login
    A-->>F: 200 + JWT
    F->>F: Guarda o token e envia em Authorization: Bearer
```

Regras: senha com no mínimo 8 caracteres; email duplicado responde 409; sem o aceite da política o cadastro é recusado.

## 2. Triagem (fluxo principal)

```mermaid
flowchart TD
    A[Usuário descreve sintomas e idade] --> B[POST /api/triagem/iniciar]
    B --> C{Entrevista adaptativa}
    C -->|IA gera próxima pergunta| D[Usuário responde<br/>POST /api/triagem/id/mensagem]
    D --> C
    C -->|IA indica que tem o suficiente<br/>ou 10 perguntas| E[Entrevista encerrada]
    C -->|Usuário encerra antes| E
    E --> F[POST /api/triagem/id/analisar]
    F --> G[RAG busca documentos relacionados]
    G --> H[Gemini gera a análise]
    H --> I{Validador ético}
    I -->|aprovado| J[Resultado gravado e exibido]
    I -->|reprovado| K[Nova tentativa ou erro amigável]
```

Status da sessão: `EM_PROGRESSO` → `ANALISANDO` → `CONCLUIDA` (ou `CANCELADA` / `ERRO`). Motivo de encerramento: `SUFICIENTE`, `LIMITE_PERGUNTAS` ou `ANTECIPADO`.

Fluxos alternativos:
- **Sem sintomas ou texto curto**: a validação recusa (menos de 10 caracteres) e o usuário continua na mesma tela.
- **Informação insuficiente**: a IA faz novas perguntas, no mínimo 2 e no máximo 10.
- **IA indisponível**: a API responde 503 e a tela mostra uma mensagem para tentar mais tarde; nada é gravado pela metade.
- **Acesso à triagem de outra pessoa**: responde 404 (não revela que ela existe) e fica registrado no log de auditoria.

## 3. Histórico de triagens

```mermaid
flowchart LR
    A[Usuário abre /historico] --> B[GET /api/triagem/historico?nivelUrgencia=&inicio=&fim=&pagina=&tamanho=]
    B --> C[Lista paginada só com as triagens do usuário]
    C --> D[Clica numa triagem]
    D --> E[GET /api/triagem/id/resultado]
```

Filtros por nível de urgência e período, paginação (20 itens por página por padrão), mais recentes primeiro.

## 4. Privacidade (LGPD)

```mermaid
flowchart LR
    A[/perfil] --> B[GET /api/usuario/perfil<br/>nome, email, cadastro, consentimento]
    A --> C[Excluir conta]
    C --> D[Confirma com a senha]
    D --> E[DELETE /api/usuario/conta]
    E --> F[Apaga conta, triagens,<br/>mensagens e resultados]
    F --> G[Token deixa de valer]
```

## 5. Painel administrativo

```mermaid
flowchart LR
    A[Administrador abre /admin] --> B{Conta tem papel ADMIN?}
    B -->|não| C[403 e registro PERMISSAO_NEGADA na auditoria]
    B -->|sim| D[Escolhe o período]
    D --> E[GET /api/admin/indicadores?inicio=&fim=]
    E --> F[Triagens por dia ou mês, distribuição por nível<br/>e taxa de encerramento antecipado]
```

Só números agregados: nenhum nome, email ou texto de sintoma sai por essa rota. Períodos de até 62 dias são agrupados por dia; maiores, por mês. O papel ADMIN é dado pela variável `APP_ADMIN_EMAILS` (ver [[ADR 014|Decisoes-Tecnicas]]).
