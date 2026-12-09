<div align="center">

<img src="assets/logo.svg" alt="HelpeMe" height="64">

# HelpeMe

**Portal interno de chamados de TI: usuários abrem e acompanham solicitações, administradores priorizam, tratam e acompanham tudo em um dashboard.**

![Linguagem](https://img.shields.io/github/languages/top/Sena32/helpeme)
![Status](https://img.shields.io/badge/status-demo%20no%20ar-brightgreen)

[Demo](https://helpeme.vercel.app/) · [Documentação](docs/) · [Reportar problema](https://github.com/Sena32/helpeme/issues)

</div>

## Sobre

Sistema fullstack de solicitações para o setor de TI, desenvolvido com SDD (specs em [`docs/specs/`](docs/specs/)) e TDD, com testes em todas as camadas. A demo está em **https://helpeme.vercel.app/**; o primeiro acesso pode levar alguns segundos, porque o backend "dorme" no plano gratuito do Render.

## Solução

- **Usuário:** abre chamados com categoria, descrição e até 5 imagens, e acompanha status, prioridade e resolução.
- **Administrador:** dashboard com indicadores e gráficos, tabela com busca, filtros e paginação, tratamento com prioridade e resolução, gestão de categorias e usuários.
- **Backend:** escopo por perfil, transições de status validadas, anexos validados por assinatura, concorrência otimista.
- **Interface:** tema claro e escuro, contraste AA, navegação por teclado, textos em pt-BR.

## Stack

React 19 + Vite · NestJS 11 · MongoDB 7 · Tailwind + shadcn/ui · TanStack Query · Jest + Vitest · Docker Compose · Vercel + Render + Atlas

## Como instalar

Pré-requisitos: Docker com Compose v2 (ou Node 22+ para rodar fora do Docker).

```bash
git clone https://github.com/Sena32/helpeme.git
cd helpeme
cp .env.example .env
```

## Como executar

### Com Docker (recomendado)

```bash
docker compose up --build
```

A aplicação abre em http://localhost:8080 e a API em http://localhost:8080/api.

### Local

Mongo no Docker e apps com Node: passo a passo em [docs/SETUP.md](docs/SETUP.md#sem-docker-mongo-no-docker-apps-com-node). Deploy de produção: [docs/deploy-production.md](docs/deploy-production.md).

## Testes

```bash
cd backend && npm test
cd frontend && npm test
```

Todos os comandos (infra, smoke, lint e typecheck) em [docs/SETUP.md](docs/SETUP.md#testes).

## Variáveis de ambiente

Modelo em `.env.example`; os valores de exemplo funcionam localmente. Descrição de cada uma em [docs/SETUP.md](docs/SETUP.md#variáveis-de-ambiente).

- **Backend:** `NODE_ENV`, `BACKEND_PORT`, `LOG_LEVEL`, `MONGODB_URI`, `JWT_SECRET`, `JWT_EXPIRES_IN`, `COOKIE_SECURE`, `BCRYPT_ROUNDS`, `CORS_ORIGIN`, `THROTTLE_TTL`, `THROTTLE_LIMIT`, `UPLOAD_DIR`, `MAX_UPLOAD_SIZE_MB`, `MAX_FILES_PER_REQUEST`, `PAGINATION_MAX_LIMIT`
- **Seed:** `RUN_SEED`, `ADMIN_ROOT_NAME`, `ADMIN_ROOT_EMAIL`, `ADMIN_ROOT_PASSWORD`, `SEED_USER_NAME`, `SEED_USER_EMAIL`, `SEED_USER_PASSWORD`
- **Mongo:** `MONGO_INITDB_ROOT_USERNAME`, `MONGO_INITDB_ROOT_PASSWORD`, `MONGO_DB_NAME`
- **Frontend:** `FRONTEND_PORT`, `VITE_API_BASE_URL`

## Usuários para teste

| Perfil | E-mail | Senha |
|---|---|---|
| Admin | `admin@admin.com` | `Admin123@` |
| User | `user@test.com` | `User123@` |

Também é possível criar uma conta na tela de login.

## Principais decisões

Sessão JWT em cookie `httpOnly` na mesma origem · camadas Controller → Service → Repository · ordenação por `priorityRank` · anexos atrás de interface de storage · concorrência otimista · erros e logs padronizados · SDD + TDD. Detalhes em [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md#decisões-técnicas).

## Documentação

- [Arquitetura](docs/ARCHITECTURE.md): módulos, fluxo, modelo de dados e decisões
- [Setup](docs/SETUP.md): execução local, variáveis, testes e problemas comuns
- [Como contribuir](docs/CONTRIBUTING.md)
- [Specs](docs/INDEX.md): requisitos, critérios de aceite, API e UI

## O que estudei aqui

- Monolito modular em NestJS com regras isoladas em funções puras
- Índices e agregações no MongoDB, concorrência otimista
- JWT em cookie `httpOnly` atrás de proxy de mesma origem
- Upload seguro de arquivos e SDD + TDD com testes de acessibilidade
- Deploy gratuito em Vercel + Render + MongoDB Atlas

## Roadmap

- [x] Chamados com anexos, dashboard, categorias e gestão de usuários
- [x] Demo pública
- [ ] CI no GitHub Actions com lint, typecheck e testes
- [ ] Demo com admin somente leitura

---
<div align="center">Feito por <a href="https://github.com/Sena32">Ailton Sena</a></div>
