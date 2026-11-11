# Visão geral

## Problema
Muita gente pesquisa sintomas na internet e encontra listas longas de doenças possíveis, sem saber se deve ir ao pronto-socorro agora, marcar uma consulta ou cuidar em casa. Ferramentas como Ada Health, WebMD e Symptomate focam em listar condições e quase sempre estão em inglês. O detalhamento do problema, a pesquisa com usuários e o benchmark estão no [RFC](https://github.com/danisantosss/Orienta-Saude/blob/main/documents/RFC.md).

## Proposta
Em vez de "adivinhar a doença", o Orienta Saúde foca em **classificar a urgência** e dizer **qual o próximo passo**: acompanhar em casa (Leve), agendar consulta em até 7 dias (Moderado), procurar atendimento em até 24 horas (Urgente) ou ir ao pronto-socorro / ligar para o SAMU agora (Emergência).

## Objetivo geral
Oferecer uma triagem inicial de sintomas, em português, que combine entrevista adaptativa por IA generativa com recuperação de conhecimento de fontes oficiais, ajudando a pessoa a decidir onde e quando buscar atendimento.

## Objetivos específicos
- Conduzir uma entrevista de 2 a 10 perguntas, geradas pela IA a partir das respostas anteriores.
- Fundamentar a análise em fontes públicas de saúde por RAG, mostrando as fontes usadas.
- Classificar o caso em 4 níveis de urgência, com sinais de alerta e orientações educativas.
- Guardar o histórico de triagens de cada usuário com filtros.
- Tratar os dados de saúde conforme a LGPD (consentimento, criptografia, exclusão da conta).

## Público-alvo
Adultos que usam a internet para entender sintomas, incluindo pessoas com pouca familiaridade com termos médicos. Personas: Maria Eduarda (estudante, quer saber se precisa ir ao médico) e Gustavo Mafra (trabalhador, quer evitar idas desnecessárias ao pronto-socorro). Detalhes no RFC, seção 2.1.

## Fora do escopo
Diagnóstico definitivo, prescrição de medicamentos, consulta online, agendamento, integração com hospitais ou planos de saúde, atendimento de emergência em tempo real e integração com dispositivos médicos.

## Métricas de sucesso
- Entrevista concluída em até 10 perguntas.
- Resultado da análise em até 10 segundos na maioria das triagens (p95).
- Nenhuma resposta da IA com certeza diagnóstica ou nome de medicamento (garantido pelo validador ético).
