# Monitoramento

## O que o backend expõe
| Endpoint | Conteúdo |
|---|---|
| `/actuator/health` | Estado da aplicação e do banco (usado pelo teste de saúde do deploy e pelas probes do Container Apps) |
| `/actuator/prometheus` | Métricas no formato do Prometheus: tempo e quantidade de requisições por endpoint e status, JVM (memória, threads, GC), pool de conexões |

## Ambiente local (Docker Compose)
- Prometheus em http://localhost:9090 coleta `backend:8080/actuator/prometheus` (configuração em `monitoramento/prometheus.yml`).
- Grafana em http://localhost:3001 já vem com o Prometheus configurado como fonte de dados.

Consultas úteis no Prometheus:
```promql
# requisições por segundo por endpoint
sum by (uri) (rate(http_server_requests_seconds_count[5m]))
# taxa de erros 5xx
sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
# tempo médio de resposta da análise
rate(http_server_requests_seconds_sum{uri="/api/triagem/{id}/analisar"}[5m]) / rate(http_server_requests_seconds_count{uri="/api/triagem/{id}/analisar"}[5m])
```

## Ambientes na Azure (Application Insights)

O agente Java do **Application Insights** vai dentro da imagem do backend e só liga quando o Container App tem a variável `APPLICATIONINSIGHTS_CONNECTION_STRING` (secret `appinsights-conexao`). Há um recurso por ambiente: `appi-orienta-saude-homolog` e `appi-orienta-saude-prod`, ligados ao Log Analytics do ambiente `cae-orienta-saude`. Decisão: [[ADR 012|Decisoes-Tecnicas]].

**O que é coletado, sem mudar o código:** requisições (rota, status, tempo), exceções, chamadas ao MySQL e ao Gemini, logs de INFO para cima e as métricas do Micrometer, inclusive a métrica de negócio `orienta.triagens.concluidas` (por nível de urgência).

**Cuidados de custo e privacidade:**
- requisições do `/actuator` são descartadas (amostragem 0%);
- respostas 4xx (login errado, token expirado) não contam como falha do servidor;
- limite de ingestão de 0,15 GB por dia no workspace, para não sair da faixa gratuita;
- nenhum dado de saúde é registrado em log, e o SQL aparece mascarado.

**Alertas por e-mail (produção):**

| Alerta | Condição |
|---|---|
| `alerta-erros-backend-prod` | mais de 5 requisições com erro em 5 minutos |
| `alerta-dependencias-prod` | mais de 5 falhas em dependências (MySQL, Gemini) em 5 minutos |
| `alerta-reinicios-backend-prod` | mais de 2 reinícios do contêiner em 15 minutos |

Consultas prontas (KQL) em [`infra/azure/consultas-monitoramento.kql`](https://github.com/danisantosss/Orienta-Saude/blob/main/infra/azure/consultas-monitoramento.kql): triagens por nível e por dia, requisições com erro, tempo de resposta (mediana e p95), chamadas ao Gemini, exceções e logs de aviso. A configuração está em [`infra/azure/configurar-monitoramento.sh`](https://github.com/danisantosss/Orienta-Saude/blob/main/infra/azure/configurar-monitoramento.sh).

Os eventos de segurança ficam também na tabela `logs_auditoria` do banco (ver [[Segurança e LGPD|Seguranca-e-LGPD]]).

### Como investigar um erro em produção
1. No portal da Azure, abrir `appi-orienta-saude-prod` → **Falhas** (ou rodar a consulta 5 do arquivo KQL).
2. Abrir a exceção: o `operation_Id` liga a exceção à requisição que a causou e às chamadas ao banco e ao Gemini.
3. Se for falha do Gemini, aparece `IaIndisponivelException` (a tela mostrou "serviço indisponível").
4. Reproduzir em homologação, corrigir em `dev` e publicar pelo PR.

Não há teste de disponibilidade (ping periódico) de propósito: ele manteria o backend sempre ligado e acabaria com a escala a zero, que mantém o projeto dentro do crédito de estudante.
