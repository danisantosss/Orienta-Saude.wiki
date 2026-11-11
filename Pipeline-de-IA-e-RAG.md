# Pipeline de IA e RAG

## Modelos
| Uso | Modelo | Configuração |
|---|---|---|
| Entrevista e análise | `gemini-3.5-flash-lite` | `GEMINI_MODELO_TEXTO` |
| Embeddings (busca semântica) | `gemini-embedding-001` | `GEMINI_MODELO_EMBEDDING` |

Chamadas REST pelo `GeminiClient`, chave no cabeçalho `x-goog-api-key`, timeout de 10 s. Qualquer falha vira `IaIndisponivelException` → HTTP 503.

## Base de conhecimento
19 documentos JSON (febre, tosse, dor no peito, falta de ar, dor de cabeça, diarreia, tontura, ...), cada um com: sintoma, palavras-chave, fonte e URL oficial (gov.br, Fiocruz, OMS), conteúdo, condições relacionadas, indicadores de urgência por nível, orientações e sinais de alerta. Um teste automatizado garante que toda URL é `https` e de domínio oficial.

## Etapa 1: entrevista adaptativa
1. O `PromptBuilder` monta o prompt com idade, sintomas e o histórico de perguntas e respostas. **Nome e email nunca entram** (há teste para isso).
2. O Gemini devolve a próxima pergunta ou indica que já tem informação suficiente.
3. O `EntrevistaService` aplica os limites: no mínimo 2 perguntas, no máximo 10.

## Etapa 2: recuperação (RAG)
```mermaid
flowchart LR
    Q[Sintomas + respostas] --> E{Índice de embeddings<br/>disponível?}
    E -->|sim| V[Embedding da consulta]
    V --> C[Similaridade de cosseno<br/>com os 19 documentos]
    C --> F[Filtra ≥ 0,7<br/>máx. 10 documentos]
    E -->|não, erro ou >8 s| K[Busca por palavras-chave]
    F --> P[Contexto do prompt]
    K --> P
```
- O índice é gerado uma vez, em lote, e fica em memória. A base é pequena, então não precisa de banco vetorial.
- Se o Gemini de embeddings falhar ou passar de 8 s, a busca cai para palavras-chave (palavras inteiras, sem acento). A triagem nunca para por causa do RAG.
- Os documentos usados ficam registrados no resultado e aparecem como **fontes** na tela.

## Etapa 3: análise
1. O prompt de análise junta a entrevista e o contexto do RAG e pede um JSON com `nivelUrgencia`, condições possíveis, explicação, orientações, sinais de alerta e quando buscar atendimento.
2. O `AnaliseService` faz até 3 tentativas (1 + 2), com intervalo de 2 s e limite total de 30 s. Uma tentativa falha se o Gemini cair, se o JSON vier inválido ou se o validador ético reprovar.

## Etapa 4: validador ético
O `ValidadorEtico` confere a resposta **antes** de gravar ou mostrar:
- bloqueia certeza diagnóstica ("você tem", "diagnóstico confirmado", "você sofre de"...);
- bloqueia nomes de medicamentos e padrões de dose;
- exige um nível de urgência válido;
- acrescenta sempre o aviso de que o conteúdo é educativo e o número do SAMU.

Se reprovar, a próxima tentativa usa um prompt de reforço. Se todas falharem, o usuário recebe uma mensagem amigável (503).

## Limitações conhecidas
- O resultado pode variar entre execuções (modelo generativo).
- Com o limiar de 0,7, às vezes aparecem fontes pouco relacionadas ao sintoma.
- O plano gratuito tem cota diária (ver [[ADR 005|Decisoes-Tecnicas]]).
