# Como contribuir

1. Abra uma issue descrevendo o problema ou a ideia.
2. Crie uma branch a partir de `master`: `feat/<descricao>` ou `fix/<descricao>`.
3. Se o comportamento mudar, atualize primeiro a spec em [`docs/specs/`](specs/) (SDD) e escreva o teste que falha (TDD).
4. Rode os testes, o lint e o typecheck do app que você alterou antes do commit:
   ```bash
   cd backend && npm test && npm run lint && npm run typecheck
   cd frontend && npm test && npm run lint && npm run typecheck
   node --test tests/infra/repo-setup.test.mjs
   ```
5. Use [Conventional Commits](https://www.conventionalcommits.org/pt-br/) em inglês: `feat:`, `fix:`, `docs:`, `refactor:`, `test:`. Cite a tarefa do roadmap quando houver, por exemplo `feat(requests): create request endpoint (T-08)`.
6. Abra o PR descrevendo o que mudou e como testar.

## Padrões do código

- Identificadores em inglês; textos de interface e mensagens de erro em pt-BR.
- TypeScript estrito, sem `any`.
- Backend em camadas Controller → Service → Repository; acesso ao Mongo só nos repositories.
- Nenhuma credencial, URL ou limite fixo no código: tudo vem do `.env` (modelo em `.env.example`).
- Testes citam o critério de aceite no nome, por exemplo `it('AC-12: rejects description shorter than 50 chars')`.
- Formatação com Prettier (`npm run format` em cada app) e lint com ESLint.
- Regras completas em [`.claude/rules/`](../.claude/rules/).
