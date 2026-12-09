# Arquitetura: HelpeMe

> As specs em [`docs/specs/`](specs/) são a fonte da verdade. Este documento é uma visão geral para quem chega ao projeto; os detalhes estão em [SPEC-03](specs/03-architecture.md) (infra), [SPEC-04](specs/04-data-model.md) (dados) e [SPEC-05](specs/05-api-contract.md) (API).

## Visão geral

Monorepo com um **monolito modular em NestJS** (backend), uma **SPA React** (frontend) e **MongoDB**. O frontend e a API são servidos na **mesma origem**: o nginx (Docker) ou os rewrites da Vercel (demo) repassam `/api/*` ao backend, então o cookie de sessão `httpOnly` funciona sem CORS.

```mermaid
flowchart LR
    Browser[Navegador] --> Proxy[nginx / Vercel rewrites]
    Proxy -->|arquivos estáticos| SPA[Frontend React + Vite]
    Proxy -->|/api/*| API[Backend NestJS]
    API --> Auth[auth]
    API --> Users[users]
    API --> Categories[categories]
    API --> Requests[requests + anexos]
    API --> Dashboard[dashboard]
    API --> Health[health]
    Users --> DB[(MongoDB)]
    Categories --> DB
    Requests --> DB
    Dashboard --> DB
    Requests --> Disk[(Volume de uploads)]
```

## Módulos

| Módulo | Responsabilidade | Pasta |
|---|---|---|
| auth | Login, cadastro, sessão JWT em cookie `httpOnly`, rate limit | `backend/src/modules/auth` |
| users | Listagem, criação e edição de usuários e admins | `backend/src/modules/users` |
| categories | Categorias de chamado (criar, desativar) | `backend/src/modules/categories` |
| requests | Chamados, transições de status, prioridade e anexos | `backend/src/modules/requests` |
| dashboard | Indicadores e gráficos num único `aggregate` com `$facet` | `backend/src/modules/dashboard` |
| health | Health check usado pelo Docker e pelo smoke | `backend/src/modules/health` |
| common | Guards, filtros de erro, logging (pino), decorators, enums | `backend/src/common` |
| config | Validação das variáveis de ambiente na inicialização | `backend/src/config` |
| database | Conexão, índices e seed idempotente | `backend/src/database` |
| frontend | Telas por funcionalidade (`features/`), cliente HTTP (`api/`), hooks TanStack Query, schemas | `frontend/src` |

## Fluxo principal: tratamento de um chamado

1. O admin abre o chamado na tabela e escolhe a prioridade ou a próxima etapa na tela de detalhe (`frontend/src/features/admin`).
2. O hook de mutação chama a API via `frontend/src/api`, que envia o cookie de sessão pela mesma origem.
3. No backend, o guard valida o JWT e o perfil `ADMIN`; o controller de `requests` recebe o DTO validado.
4. O service confere a transição numa função pura (`RESOLVED` é final) e grava com `findOneAndUpdate` condicionado ao status lido. Se outro admin alterou antes, a resposta é 409.
5. Erros saem sempre no formato `{ statusCode, error, message, requestId }`, e o log JSON registra `requestId`, `userId` e latência.

## Modelo de dados

```mermaid
erDiagram
    USERS ||--o{ REQUESTS : "createdBy"
    USERS ||--o{ REQUESTS : "resolvedBy (admin)"
    CATEGORIES ||--o{ REQUESTS : "category"
    REQUESTS ||--o{ ATTACHMENT : "embutido (máx. 5)"
    USERS {
        ObjectId _id
        string name
        string email
        string passwordHash
        Role role
    }
    CATEGORIES {
        ObjectId _id
        string name
        boolean isDefault
        boolean isActive
    }
    REQUESTS {
        ObjectId _id
        string title
        string description
        RequestStatus status
        Priority priority
        number priorityRank
        string adminNote
        string resolution
        Date resolvedAt
    }
    ATTACHMENT {
        string id
        string originalName
        string storedName
        string mimeType
        number sizeBytes
    }
```

Campos, regras e índices completos em [SPEC-04](specs/04-data-model.md).

## Estrutura

```
backend/    NestJS (src/modules: auth, users, categories, requests, dashboard, health; common; config; database/seeds)
frontend/   React (src: api, hooks, schemas, types, components, features)
docs/specs/ Especificações (visão, requisitos, critérios de aceite, arquitetura, dados, API, UI, roadmap)
tests/      Testes de infraestrutura e smoke ponta a ponta
scripts/    smoke.sh
```

## Decisões técnicas

1. **Sessão em cookie httpOnly com mesma origem.** O JWT fica em cookie `httpOnly` e `SameSite=Lax`, fora do alcance de JavaScript. O nginx (e o Vite, localmente) faz proxy de `/api`, então não há CORS nem token no `localStorage`. Login e cadastro têm rate limit.
2. **Camadas Controller → Service → Repository.** As regras ficam nos services, e o acesso ao Mongo fica só nos repositories, o que facilita testar com fakes e com `mongodb-memory-server`.
3. **Ordenação por prioridade com `priorityRank`.** É um campo numérico derivado (Alta=3 … sem prioridade=0) com índices compostos seguindo a regra ESR, para ordenar e paginar de forma estável no Mongo. O dashboard sai de um único `aggregate` com `$facet`.
4. **Anexos em disco atrás de uma interface de storage.** Os arquivos ficam em memória até todos passarem pela validação de tipo e assinatura; só então vão para o volume, com nome UUID. Se algo falhar, nada fica gravado. O download é feito por endpoint autenticado com checagem de dono. Trocar por S3 exige apenas outra implementação da interface.
5. **Tratamento atômico e auditável.** As transições obedecem a uma função pura testada, e a gravação usa `findOneAndUpdate` condicionado ao status lido, o que evita sobrescrever alterações concorrentes (responde 409).
6. **Observabilidade e erros padronizados.** O log é JSON (pino) com `requestId`, `userId` e latência, sem dados sensíveis. Todo erro segue o formato `{ statusCode, error, message, requestId }` com mensagens em pt-BR.
7. **SDD + TDD.** As specs em `docs/specs/` são a fonte da verdade; cada tarefa do roadmap começou por um teste falhando e virou um commit. As premissas tomadas durante o desenvolvimento estão em `docs/specs/08-open-questions.md`.

ADRs curtas em [SPEC-03](specs/03-architecture.md).

## Regras de negócio garantidas no backend

- Escopo por perfil: o usuário só enxerga o que é seu; acesso indevido responde 404.
- Transições de status válidas: `RESOLVED` é final.
- Anexos: até 5 imagens JPG/PNG de até 5 MB, validadas por tipo, tamanho, quantidade e assinatura do arquivo.
- Descrição do chamado entre 50 e 1000 caracteres.

## Pontos de atenção

- Não há CI: lint, typecheck e testes só rodam localmente.
- A demo pública usa o admin root com senha conhecida; qualquer visitante pode alterar os dados da demo.
- Os anexos ficam em disco local (volume); no Render gratuito eles não persistem entre deploys. Trocar por S3 exige só outra implementação da interface de storage.
