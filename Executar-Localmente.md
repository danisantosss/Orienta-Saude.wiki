# Executar localmente

## Com Docker (recomendado)
Pré-requisitos: Docker com Docker Compose e uma chave da API do Gemini (https://aistudio.google.com/apikey).

```bash
git clone https://github.com/danisantosss/Orienta-Saude.git
cd Orienta-Saude
cp .env.example .env    # preencha GEMINI_API_KEY
docker compose up --build
```

| Serviço | Endereço |
|---|---|
| Site | http://localhost:3000 |
| API | http://localhost:8080 |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3001 (admin / admin) |
| MySQL | localhost:3306 (root / root) |

Parar: `docker compose down` (com `-v` apaga os dados).

## Sem Docker
Pré-requisitos: Java 17, Maven 3.9+, Node.js 22 e MySQL 8 em `localhost:3306`.

```bash
# backend
cd backend
export GEMINI_API_KEY=sua-chave
mvn spring-boot:run          # profile dev, cria o banco orienta_saude

# frontend (outro terminal)
cd frontend
npm install
echo "VITE_API_URL=" > .env.local   # chamadas vão para /api e o Vite repassa ao backend
npm run dev                  # http://localhost:3000
```

## Variáveis de ambiente
| Variável | Uso |
|---|---|
| `GEMINI_API_KEY` | Chave do Gemini (obrigatória para a triagem) |
| `DB_URL`, `DB_USERNAME`, `DB_PASSWORD` | Banco (no `dev` o padrão é root/root em localhost) |
| `JWT_SECRET` | Assinatura do JWT (mínimo 256 bits) |
| `APP_CRIPTOGRAFIA_CHAVE` | Chave AES-256 em Base64 (`openssl rand -base64 32`), obrigatória no `prod` |
| `SPRING_PROFILES_ACTIVE` | `dev` (padrão) ou `prod` |
| `GEMINI_MODELO_TEXTO`, `GEMINI_MODELO_EMBEDDING` | Troca de modelo sem mudar código |
| `VITE_API_URL` | Endereço da API no frontend (vazio = mesmo endereço do site) |

## Problemas comuns
- **Erro de CORS no navegador**: rode o frontend com `VITE_API_URL=` vazio para usar o proxy do Vite.
- **Triagem responde 503**: falta `GEMINI_API_KEY` ou a cota gratuita do dia acabou.
- **`mvn verify` falha ao iniciar**: os testes precisam do Docker rodando (Testcontainers).
