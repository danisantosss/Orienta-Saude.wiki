# Modelo de dados

Banco relacional MySQL 8. As tabelas são geradas a partir das entidades JPA (`ddl-auto: update`). O DER original do RFC (proposta, antes da implementação; o modelo real é o diagrama abaixo): ![DER](https://raw.githubusercontent.com/danisantosss/Orienta-Saude/main/images/DER.png)

## Diagrama atual

Nomes reais das tabelas e colunas (os tipos são simplificados).

```mermaid
erDiagram
    usuarios ||--o{ sessoes_triagem : "faz"
    sessoes_triagem ||--|{ mensagens_triagem : "contém"
    sessoes_triagem ||--o| resultados_triagem : "gera"

    usuarios {
        bigint id PK
        varchar nome
        varchar email UK
        varchar senha_hash "BCrypt"
        datetime criado_em
        datetime atualizado_em
        boolean ativo
        varchar papel "USUARIO, ADMIN"
        datetime consentimento_em "LGPD"
        varchar versao_politica "LGPD"
    }
    sessoes_triagem {
        bigint id PK
        bigint usuario_id FK
        text sintomas_iniciais "cifrado"
        int idade_paciente
        varchar status "EM_PROGRESSO, ANALISANDO, CONCLUIDA, CANCELADA, ERRO"
        varchar motivo_encerramento "SUFICIENTE, LIMITE_PERGUNTAS, ANTECIPADO"
        datetime iniciada_em
        datetime finalizada_em
    }
    mensagens_triagem {
        bigint id PK
        bigint sessao_id FK
        varchar papel "SISTEMA, USUARIO, ASSISTENTE"
        text conteudo "cifrado"
        int ordem_sequencia
        datetime criada_em
    }
    resultados_triagem {
        bigint id PK
        bigint sessao_id FK "único"
        varchar nivel_urgencia "LEVE, MODERADO, URGENTE, EMERGENCIA"
        text condicoes_json "cifrado"
        text explicacao_educativa "cifrado"
        text orientacoes_gerais "cifrado"
        text sinais_alerta "cifrado"
        text quando_buscar_atendimento "cifrado"
        text disclaimer
        text nota_limitacao "cifrado"
        text documentos_rag_usados
        datetime criado_em
    }
    logs_auditoria {
        bigint id PK
        bigint usuario_id "pode ser nulo"
        varchar ip
        varchar tipo_evento "LOGIN_FALHO, LOGIN_BLOQUEADO, ACESSO_NEGADO, PERMISSAO_NEGADA, TOKEN_INVALIDO, LIMITE_EXCEDIDO, EXCLUSAO_SOLICITADA"
        datetime criado_em
    }
```

## Decisões
- **Cifrado** = gravado com AES-256-GCM pelo `CriptografiaConverter` (prefixo `enc:v1:`). Quem acessa o banco direto não lê os sintomas nem a análise.
- **Exclusão em cascata**: apagar o usuário apaga sessões, mensagens e resultados (`cascade = ALL`, `orphanRemoval`), o que atende à exclusão da conta da LGPD.
- **Enums como texto** (`EnumType.STRING`): o banco fica legível e a ordem dos enums pode mudar sem corromper dados.
- **Base de conhecimento fora do banco**: os 19 documentos do RAG ficam em JSON em `backend/src/main/resources/knowledge-base/` e os embeddings ficam em memória (ver [[Pipeline de IA e RAG|Pipeline-de-IA-e-RAG]]).
- **Auditoria sem chave estrangeira**: `logs_auditoria.usuario_id` é só um número, sem FK, e o registro nunca guarda nome, email ou dado de saúde. Quando a pessoa exclui a conta, os registros dela ficam anônimos (`usuario_id` vira nulo) e fica gravado só que uma exclusão aconteceu.
- **Diferenças em relação ao DER da RFC**: as tabelas `administrador`, `sintoma` e `triagem_sintoma` não foram criadas. O administrador virou o campo `papel` (ver [[ADR 014|Decisoes-Tecnicas]]) e os sintomas ficam no texto da triagem e nas mensagens da entrevista, porque a entrevista adaptativa trabalha com texto livre.
