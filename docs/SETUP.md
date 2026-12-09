# Setup: HelpeMe

## Pré-requisitos

| Ferramenta | Versão | Como verificar |
|---|---|---|
| Docker | com Compose v2 | `docker compose version` |
| Node.js | 22+ (só para rodar fora do Docker) | `node --version` |
| npm | o que vem com o Node | `npm --version` |

## Rodando localmente

```bash
git clone https://github.com/Sena32/helpeme.git
cd helpeme
cp .env.example .env   # os valores de exemplo já funcionam localmente
```

### Com Docker (recomendado)

```bash
docker compose up --build
```

Sobe `mongo`, `backend` e `frontend`; o backend cria os índices e roda o seed (admin root, usuário de teste e categorias padrão) na inicialização.

| O quê | Endereço |
|---|---|
| Aplicação | http://localhost:8080 |
| API (via nginx, mesma origem) | http://localhost:8080/api |
| API (direto no backend) | http://localhost:3000/api |
| Health check | http://localhost:8080/api/health |

### Sem Docker (Mongo no Docker, apps com Node)

O `docker-compose.dev.yml` expõe o Mongo apenas em `127.0.0.1:27017` (em produção ele não tem porta publicada).

```bash
# 1) Mongo
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d mongo

# 2) Backend (outro terminal) — aponta para o Mongo local e grava anexos em ./uploads
cd backend && npm install
MONGODB_URI='mongodb://helpeme:change-me-mongo@localhost:27017/helpeme?authSource=admin' \
UPLOAD_DIR=./uploads npm run start:dev

# 3) Frontend (outro terminal) — http://localhost:5173, com proxy de /api para o backend
cd frontend && npm install && npm run dev
```

Backend e frontend leem o `.env` da raiz; variáveis passadas na linha de comando têm prioridade.

### Produção

Guia de deploy com MongoDB Atlas, backend no Render e frontend na Vercel: [deploy-production.md](deploy-production.md).

## Variáveis de ambiente

Todas vêm do `.env` (modelo em `.env.example`); nenhuma credencial fica no código. O backend valida tudo na inicialização e não sobe se faltar algo.

| Variável | Uso | Exemplo |
|---|---|---|
| `NODE_ENV` | Ambiente (`development`, `production`, `test`); em produção os índices não são criados automaticamente pelo Mongoose | `development` |
| `BACKEND_PORT` | Porta HTTP do backend (também usada pelo proxy do nginx e do Vite) | `3000` |
| `FRONTEND_PORT` | Porta publicada do frontend (nginx) | `8080` |
| `LOG_LEVEL` | Nível do log JSON (`fatal`…`trace`, `silent`) | `info` |
| `MONGO_INITDB_ROOT_USERNAME` | Usuário root criado pelo container do Mongo | `helpeme` |
| `MONGO_INITDB_ROOT_PASSWORD` | Senha do usuário root do Mongo | `change-me-mongo` |
| `MONGO_DB_NAME` | Nome do banco | `helpeme` |
| `MONGODB_URI` | String de conexão usada pelo backend | `mongodb://…@mongo:27017/helpeme?authSource=admin` |
| `JWT_SECRET` | Segredo de assinatura do JWT (use um valor longo e aleatório) | `change-me-…` |
| `JWT_EXPIRES_IN` | Validade da sessão (formato `ms`: `15m`, `1h`, `1d`) | `1h` |
| `COOKIE_SECURE` | Envia o cookie de sessão só por HTTPS (`true` em produção com TLS) | `false` |
| `BCRYPT_ROUNDS` | Custo do hash de senha | `10` |
| `CORS_ORIGIN` | Origem permitida para CORS. Validada, mas hoje não usada: o front acessa a API pela mesma origem (proxy) | `http://localhost:8080` |
| `THROTTLE_TTL` | Janela do rate limit de login/cadastro, em segundos | `60` |
| `THROTTLE_LIMIT` | Tentativas permitidas por janela | `10` |
| `RUN_SEED` | Roda o seed idempotente na inicialização | `true` |
| `ADMIN_ROOT_NAME` | Nome do admin root criado pelo seed | `Admin Root` |
| `ADMIN_ROOT_EMAIL` | E-mail do admin root | `admin@admin.com` |
| `ADMIN_ROOT_PASSWORD` | Senha do admin root (segue a política de senha) | `Admin123@` |
| `SEED_USER_NAME` | Opcional: nome do usuário de teste (`USER`) | `Jose da Silva` |
| `SEED_USER_EMAIL` | Opcional: e-mail do usuário de teste | `user@test.com` |
| `SEED_USER_PASSWORD` | Opcional: senha do usuário de teste | `User123@` |
| `UPLOAD_DIR` | Pasta dos anexos (volume `uploads-data` no Docker) | `/app/uploads` |
| `MAX_UPLOAD_SIZE_MB` | Tamanho máximo por anexo | `5` |
| `MAX_FILES_PER_REQUEST` | Anexos por solicitação | `5` |
| `PAGINATION_MAX_LIMIT` | Maior `limit` aceito nas listagens | `50` |
| `VITE_API_BASE_URL` | Base da API usada pelo frontend (build) | `/api` |

`SEED_USER_*` são "tudo ou nada": defina as três ou nenhuma. Senhas de novos usuários precisam de 8+ caracteres, com maiúscula, minúscula, número e caractere especial.

## Testes

| Comando | O que roda |
|---|---|
| `cd backend && npm test` | Jest: unitários, repositórios com `mongodb-memory-server` e e2e com Supertest |
| `cd frontend && npm test` | Vitest: hooks, schemas, telas com MSW, axe em todas as telas, contraste dos tokens |
| `node --test tests/infra/repo-setup.test.mjs` | Estrutura do repositório, Docker, `.env.example` e o README |
| `./scripts/smoke.sh` | Smoke ponta a ponta na stack Docker, passando pelo nginx |
| `SMOKE_FRESH=1 ./scripts/smoke.sh` | O mesmo smoke em um projeto isolado com banco vazio (pare a stack padrão antes) |

Qualidade: `npm run lint` e `npm run typecheck` em cada app.

## Banco de dados

Não há migrations. Na inicialização, o backend cria os índices e, com `RUN_SEED=true`, roda o seed idempotente: admin root, usuário de teste (se `SEED_USER_*` estiverem definidas) e as 5 categorias padrão.

## Problemas comuns

| Sintoma | Solução |
|---|---|
| O backend não sobe e acusa variável ausente | Falta algo no `.env`. Compare com `.env.example`; `SEED_USER_*` precisam estar as três definidas ou nenhuma. |
| Backend local não conecta no Mongo | Suba o Mongo com o `docker-compose.dev.yml`, que publica a porta só em `127.0.0.1:27017`, e passe o `MONGODB_URI` com `localhost`. |
| O primeiro acesso à demo demora | O backend está no plano gratuito do Render e "dorme" após inatividade. Aguarde alguns segundos. |
| `SMOKE_FRESH=1 ./scripts/smoke.sh` falha por conflito de porta | Pare a stack padrão (`docker compose down`) antes de rodar o smoke isolado. |
