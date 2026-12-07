# Plano de envios — repositório final (ENADE)

Atualizado em 06/12/2026. Este documento detalha **o que falta enviar** para o repositório oficial, depois do lote do Henrique. A ordem de envio continua sendo:

1. **Henrique** (concluído)
2. **Irapuam**
3. **Jordan**
4. **Mayara**
5. **Henrique** — commit final do CI (somente depois do 4º envio)

> Regra de ouro: **nunca** use `git add .` ou `git add -A`. Adicione sempre os caminhos explícitos listados aqui.

---

## 0. O que o Henrique já enviou

Estes arquivos **não devem ser copiados de novo** pelos outros integrantes. Se algum colega já os tem na pasta local, deixe como está e só rode `git pull`.

### Commit 1 — `chore: adiciona configuracao base, dependencias e ambiente Docker`

```
.gitattributes
.gitignore
.dockerignore
.env.example
README.md
AGENTS.md
package.json
package-lock.json
tsconfig.json
next.config.ts
postcss.config.mjs
eslint.config.mjs
vitest.config.mts
playwright.config.ts
docker-compose.yml
Dockerfile
```

### Commit 2 — `feat(db): adiciona schema Prisma, migracoes e seed`

```
prisma/schema.prisma
prisma/migrations/
prisma/seed.ts
lib/prisma.ts
scripts/node-compat.mjs
scripts/postgres/
```

### Commit 3 — `feat(auth): adiciona Better Auth, sessao e controle de acesso por perfil`

```
lib/auth.ts
lib/session.ts
lib/access.ts
app/api/auth/[...all]/route.ts
scripts/set-user-role.ts
tests/access.test.ts
```

### Commit 4 — `feat(api): adiciona endpoints de revisao e curadoria de questoes`

```
app/api/admin/questions/route.ts
app/api/admin/questions/[id]/route.ts
lib/answer-key.ts
```

### Commit 5 — `feat(api): adiciona listagem de edicoes, simulados, correcao e historico`

```
lib/simulation.ts
app/api/simulations/route.ts
app/api/simulations/[id]/route.ts
app/api/editions/route.ts
tests/simulation.test.ts
```

### Commit 6 — `docs: adiciona base de conhecimento e fixture de E2E`

```
knowledgeBase/
```

Inclui `knowledgeBase/EQUIPE_5_VFINAL.pdf`, que é **fixture obrigatória dos testes E2E** e por isso já está no repositório.

### Pendente do Henrique

```
.github/workflows/ci.yml
```

O CI só deve ser commitado **depois do 4º envio** (ver seção 5), para não deixar os pushes parciais vermelhos.

---

## 1. Regras gerais para todos

Antes de copiar qualquer coisa, na pasta do **repositório final**:

```bash
git checkout main
git pull origin main
```

Ao copiar:

- Copie apenas os arquivos/pastas da sua seção, mantendo a estrutura de diretórios.
- **Não copie** `.env`, `next-env.d.ts`, `node_modules/`, `.next/`, `uploads/`, `.local/`.
- **Não copie** `guia_de_entrega_e_divis_o_de_commits.md` (documento interno).
- O `.env` de cada um é criado localmente com `cp .env.example .env`.
- Antes de cada commit, rode `git status` e confirme que não entrou arquivo de outro integrante.

---

## 2. Irapuam — Worker, extração de PDF e upload

### Commit 1 — `feat(parser): adiciona extracao de questoes, alternativas e marcadores visuais`

```bash
git add lib/pdf-parser.ts lib/pdf-analysis.ts lib/pdf-markers.ts \
  tests/pdf-parser.test.ts

git commit -m "feat(parser): adiciona extracao de questoes, alternativas e marcadores visuais"
```

### Commit 2 — `feat(worker): adiciona processamento de importacao e fila pg-boss`

```bash
git add lib/import-processor.ts lib/queue.ts worker/index.ts

git commit -m "feat(worker): adiciona processamento de importacao e fila pg-boss"
```

### Commit 3 — `feat(upload): adiciona APIs de importacao, gabarito e entrega de PDFs`

```bash
git add app/api/admin/imports/route.ts "app/api/admin/imports/[id]/route.ts" \
  app/api/admin/answer-keys/route.ts "app/api/admin/files/[id]/route.ts"

git commit -m "feat(upload): adiciona APIs de importacao, gabarito e entrega de PDFs"
```

### Commit 4 — `chore(scripts): adiciona importador e validador de provas oficiais`

```bash
git add scripts/import-official-edition.ts scripts/validate-official-enade.ts

git commit -m "chore(scripts): adiciona importador e validador de provas oficiais"
```

### Commit 5 — `test(fixtures): adiciona provas oficiais, gabaritos e manifest do ENADE`

```bash
git add data/official-enade/

git commit -m "test(fixtures): adiciona provas oficiais, gabaritos e manifest do ENADE"
```

> Depois deste commit, valide o parser:
>
> ```bash
> npm run validate:official-enade
> ```

### Arquivos do Irapuam (conferência)

```
lib/pdf-parser.ts
lib/pdf-analysis.ts
lib/pdf-markers.ts
lib/import-processor.ts
lib/queue.ts
worker/index.ts
app/api/admin/imports/route.ts
app/api/admin/imports/[id]/route.ts
app/api/admin/answer-keys/route.ts
app/api/admin/files/[id]/route.ts
scripts/import-official-edition.ts
scripts/validate-official-enade.ts
tests/pdf-parser.test.ts
data/official-enade/   (todos os PDFs, corrections.json, manifest.json, README.md)
```

### Push

```bash
git push origin main
```

---

## 3. Jordan — Frontend administrador e login

### Commit 1 — `feat(ui): adiciona layout global, estilos e tela de autenticacao`

```bash
git add app/layout.tsx app/globals.css components/auth-screen.tsx

git commit -m "feat(ui): adiciona layout global, estilos e tela de autenticacao"
```

### Commit 2 — `feat(admin-ui): adiciona painel administrativo de importacao e curadoria`

```bash
git add components/admin-views.tsx

git commit -m "feat(admin-ui): adiciona painel administrativo de importacao e curadoria"
```

### Commit 3 — `test(e2e): adiciona cenarios administrativos e scripts de execucao`

```bash
git add tests/e2e/admin-curation-and-mobile.spec.ts \
  tests/e2e/admin-import-flow.spec.ts \
  scripts/playwright/

git commit -m "test(e2e): adiciona cenarios administrativos e scripts de execucao"
```

> `scripts/playwright/` não entrou no lote do Henrique; por isso foi alocado aqui, junto dos cenários E2E.

### Arquivos do Jordan (conferência)

```
app/layout.tsx
app/globals.css
components/auth-screen.tsx
components/admin-views.tsx
tests/e2e/admin-curation-and-mobile.spec.ts
tests/e2e/admin-import-flow.spec.ts
scripts/playwright/install.ps1
scripts/playwright/test.ps1
```

### Push

```bash
git push origin main
```

---

## 4. Mayara — Frontend aluno (último envio)

> O shell compartilhado (`dashboard.tsx`) importa tanto `admin-views` quanto `student-views`. Por isso ele fica aqui, no **último** envio, evitando que o `tsc` quebre no envio do Jordan.

### Commit 1 — `feat(student-ui): adiciona componentes compartilhados e telas de simulado do aluno`

```bash
git add components/dashboard-shared.tsx components/student-views.tsx

git commit -m "feat(student-ui): adiciona componentes compartilhados e telas de simulado do aluno"
```

### Commit 2 — `feat(ui): integra shell do dashboard e pagina inicial`

```bash
git add components/dashboard.tsx app/page.tsx

git commit -m "feat(ui): integra shell do dashboard e pagina inicial"
```

### Commit 3 — `test(e2e): adiciona fluxo completo do aluno`

```bash
git add tests/e2e/student-flow.spec.ts

git commit -m "test(e2e): adiciona fluxo completo do aluno"
```

### Arquivos da Mayara (conferência)

```
app/page.tsx
components/dashboard.tsx
components/dashboard-shared.tsx
components/student-views.tsx
tests/e2e/student-flow.spec.ts
```

### Push

```bash
git push origin main
```

---

## 5. Commit final do CI — Henrique (depois da Mayara)

Só execute **depois** que o 4º envio estiver na `main`.

```bash
git checkout main
git pull origin main
git add .github/workflows/ci.yml
git commit -m "ci: habilita pipeline de verificacao"
git push origin main
```

Antes de habilitar, corrija o passo de E2E: o workflow roda em `ubuntu-latest`, mas `npm run test:e2e` chama `powershell`. Em runner Linux normalmente existe `pwsh`, então troque o script do CI para `npx playwright test` (ou ajuste o `package.json` para usar `pwsh`).

---

## 6. Checklist final (após os 5 envios)

Qualquer integrante, na `main` atualizada:

```bash
git pull origin main
npm ci
npx tsc --noEmit
npm run lint
npm test
npm run validate:official-enade
npm run build
```

Se todos passarem, o repositório está pronto para a entrega.

---

## 7. Observações importantes

- **Fim de linha:** o `.gitattributes` do Henrique já contém `* text=auto eol=lf`, então os arquivos copiados serão normalizados no commit. Não altere esse arquivo.
- **CI durante os envios parciais:** o workflow fica fora do repositório até o commit final; por isso os envios 2–4 podem não ter build completo, e isso é esperado.
- **`app/page.tsx`:** mesmo sendo a entrada do app, é da Mayara, pois depende do shell do dashboard. Não a copie antes.
- **`components/dashboard.tsx`:** pertence à Mayara, não ao Jordan, para preservar a ordem de dependências.
- **Privacidade:** PDFs ficam em `uploads/`, que é ignorado. Nunca commite PDFs enviados por usuários.
