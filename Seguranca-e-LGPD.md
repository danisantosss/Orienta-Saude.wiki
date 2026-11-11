# Segurança e LGPD

## Segurança (OWASP Top 10)

| Risco | Medida no Orienta Saúde |
|---|---|
| Quebra de controle de acesso | Toda consulta de triagem filtra pelo usuário do token; triagem de outra pessoa responde 404 e gera log de auditoria. `/api/admin/**` exige o papel ADMIN (sem ele, 403) |
| Falhas criptográficas | Senhas com BCrypt; dados de saúde com AES-256-GCM; HTTPS em todos os ambientes (Azure) |
| Injeção | Spring Data JPA com consultas parametrizadas; `Sanitizador` remove HTML e sequências típicas de SQL dos textos; Bean Validation nos DTOs |
| Design inseguro | Validador ético na saída da IA; limites de tamanho de texto e de perguntas |
| Configuração incorreta | Segredos só em variáveis de ambiente/secrets da Azure; backend com ingress interno (fora da internet); `prod` exige chaves próprias; CORS só com as origens de `APP_CORS_ORIGENS` (vazio em produção, porque o nginx serve tudo na mesma origem) |
| Componentes vulneráveis | SonarCloud em todo PR |
| Falhas de autenticação | JWT com validade de 24 h; token inválido ou expirado responde 401 e o frontend volta ao login. Depois de 5 senhas erradas seguidas, o login daquele IP fica bloqueado por 15 minutos |
| Falhas de log e monitoramento | Tabela `logs_auditoria` com os eventos de segurança (login falho, login bloqueado, acesso negado, permissão negada, token inválido, limite excedido, exclusão de conta), gravada em transação própria e sem dado de saúde; Application Insights em produção (ver [[Monitoramento|Monitoramento]]) |

Proteções extras:
- **Limite de requisições:** no máximo 100 por minuto por IP; acima disso a API responde 429 e registra o evento na auditoria.
- **Cabeçalhos de segurança no nginx:** `Content-Security-Policy` (só recursos do próprio site, `frame-ancestors 'none'`), `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff` e `Referrer-Policy`.
- **Respostas de erro em JSON:** 401 (sem login ou token inválido) e 403 (sem permissão) com o mesmo formato das outras respostas da API.

Ainda em aberto: cifrar os registros gravados antes de a criptografia ser ligada.

## LGPD

| Princípio / direito | Como é atendido |
|---|---|
| Consentimento (art. 7º, I e art. 11, I) | Cadastro só com o aceite da política; data e versão aceitas ficam gravadas |
| Transparência (art. 9º) | Página `/privacidade` com o que é coletado, para quê e o uso do Gemini |
| Minimização (art. 6º, III) | Coleta só nome, email, senha, idade e sintomas; a IA recebe só idade, sintomas e respostas |
| Segurança (art. 46) | AES-256-GCM em repouso, BCrypt, HTTPS, backend interno |
| Acesso (art. 18, II) | `/perfil` mostra os dados da conta |
| Eliminação (art. 18, VI) | Exclusão da conta com senha apaga conta, triagens, mensagens e resultados |
| Transferência internacional (art. 33) | A política informa o processamento pelo Google (Gemini) e que o banco fica na Azure, região México (`mexicocentral`) |

Decisão sobre o Gemini: [ADR 0001](https://github.com/danisantosss/Orienta-Saude/blob/main/documents/adr/0001-plano-gratuito-gemini.md).

## Ética da IA
- A IA nunca afirma diagnóstico nem cita medicamentos (bloqueado pelo `ValidadorEtico`).
- Todo resultado mostra o aviso de conteúdo educativo e o número do SAMU (192).
- Casos de emergência mostram a recomendação de atendimento imediato em destaque.
