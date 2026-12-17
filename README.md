# Repo Template

> Template base para projetos TypeScript/Node.js com tooling moderno: **ESLint 9**, **Prettier**, **Husky**, **lint-staged**, **commitlint**, **GitHub Actions CI**.

## 🚀 Stack

| Ferramenta     | Versão | Função                         |
| -------------- | ------ | ------------------------------ |
| TypeScript     | 5.7    | Tipagem estática (strict mode) |
| ESLint         | 9.x    | Lint (flat config)             |
| Prettier       | 3.x    | Formatação                     |
| Husky          | 9.x    | Git hooks                      |
| lint-staged    | 15.x   | Lint/format só staged          |
| commitlint     | 19.x   | Conventional Commits           |
| GitHub Actions | -      | CI (typecheck, lint, format)   |

## 📁 Estrutura

```
repo-template/
├── src/
│   └── index.ts           # Smoke test
├── .husky/
│   ├── pre-commit         # npx lint-staged
│   └── commit-msg         # npx commitlint
├── .github/workflows/
│   └── ci.yml             # CI pipeline
├── eslint.config.js       # Flat config ESLint 9
├── .prettierrc            # Prettier config
├── commitlint.config.js   # Commitlint rules
├── tsconfig.json          # TypeScript strict
├── .gitignore
└── package.json
```

## 🛠️ Scripts

```bash
npm run build        # tsc (compila para dist/)
npm run lint         # ESLint
npm run format       # Prettier check
npm run format:fix   # Prettier write
npm run prepare      # Husky install
```

## 🔧 CI/CD (GitHub Actions)

Workflow `.github/workflows/ci.yml` roda em push/PR:

- `tsc --noEmit` — Type check
- `eslint .` — Lint
- `prettier --check .` — Format check

## 🪝 Git Hooks

| Hook         | Comando                    | Descrição                        |
| ------------ | -------------------------- | -------------------------------- |
| `pre-commit` | `npx lint-staged`          | Lint + format só arquivos staged |
| `commit-msg` | `npx commitlint --edit $1` | Valida Conventional Commits      |

## 📝 Commits

Formato: `<tipo>: <assunto>` (sentence-case)

Tipos permitidos: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`, `build`, `ci`, `revert`

Exemplos:

```
feat: Add user authentication
fix: Handle null pointer in parser
chore: Update dependencies
docs: Add README
```

## 🚀 Uso

```bash
# Clone e use como base
git clone https://github.com/seu-usuario/repo-template.git meu-projeto
cd meu-projeto
npm install
npm run prepare  # Instala Husky hooks
```

## 📄 Licença

MIT — Use livremente como base para seus projetos.
