# Contribuindo

## Idioma

- Código, nomes, mensagens de commit, nomes de branch e títulos de PR: **inglês**.
- Documentação (`docs/`, README): português.

## Fluxo de trabalho

- Trunk-based development: branches curtas a partir da `main`, integradas via Pull Request.
- Push direto na `main` é bloqueado por ruleset.
- PRs são integrados com **squash merge**; o título do PR vira a mensagem do commit na `main`.
- Uma branch = um objetivo. Se surgir outro assunto no meio do caminho, ele vai para outra branch.

## Nomes de branch

Formato: `<tipo>/<descricao-curta>`

- `<tipo>`: o mesmo tipo do Conventional Commits que descreve a mudança (`feat`, `fix`, `docs`...).
- `<descricao-curta>`: inglês, minúsculas, palavras separadas por hífen (kebab-case), de 2 a 5 palavras,
  dizendo **o que** muda — não repetir o tipo nem usar palavras vagas (`update`, `changes`, `stuff`).
- Opcional: incluir o número da issue quando existir (`feat/42-work-order-states`).

Exemplos:

| ✅ Bom | ❌ Ruim | Por quê |
|---|---|---|
| `feat/work-order-state-machine` | `feat/new-feature` | Não diz qual funcionalidade |
| `fix/refresh-token-reuse` | `fix/correction-bug-auth` | "fix" já significa correção; "bug-auth" não diz qual bug |
| `docs/auth-flow` | `docs/explication-about-auth` | "explication" não existe em inglês; palavras sobrando |

## Mensagens de commit

Seguimos [Conventional Commits](https://www.conventionalcommits.org/):

```
<tipo>(<escopo opcional>): <descrição>
```

- **Descrição no imperativo**, em minúsculas, sem ponto final, com até ~72 caracteres.
  Teste: a frase "If applied, this commit will **\<descrição\>**" deve fazer sentido.
- **Escopo** é o módulo afetado: `auth`, `work-orders`, `inventory`, `api`, `web`, `mobile`...
- Diga **o quê** mudou (e, se não for óbvio, o **porquê** no corpo da mensagem). O **como** está no diff.
- Um commit = uma intenção (commit atômico).
- Mudança que quebra compatibilidade: `!` após o tipo (`feat(api)!: ...`) e explicação no rodapé `BREAKING CHANGE:`.

Tipos usados:

| Tipo | Quando usar |
|---|---|
| `feat` | Nova funcionalidade para o usuário |
| `fix` | Correção de bug |
| `docs` | Somente documentação |
| `refactor` | Mudança de estrutura sem alterar comportamento |
| `test` | Adição ou correção de testes |
| `perf` | Melhoria de desempenho |
| `build` | Dependências, build, Docker |
| `ci` | Pipelines de CI/CD |
| `chore` | Manutenção que não se encaixa nos anteriores |

Exemplos:

```
✅ fix(auth): reject refresh tokens that were already used
❌ fix: corrigido bug no login
```

O segundo está em português, no particípio ("corrigido") em vez do imperativo, sem escopo e não diz
**qual** bug foi corrigido — daqui a seis meses, no `git log`, ele não ajuda ninguém.

## Checklist antes de abrir um PR

**Escopo**
- [ ] O PR tem um único objetivo; mudanças não relacionadas foram para outra branch.
- [ ] A branch está atualizada com a `main` (`git pull --rebase origin main`).

**Qualidade**
- [ ] Lint, typecheck e testes passam localmente.
- [ ] Testes novos cobrem o comportamento adicionado ou o bug corrigido.
- [ ] Não há código comentado, `console.log` de debug nem `TODO` sem contexto.

**Segurança**
- [ ] Nenhum segredo (`.env`, tokens, senhas) foi incluído.
- [ ] Entradas externas são validadas.

**Revisão**
- [ ] Revisei meu próprio diff (`git diff main...HEAD` ou a aba *Files changed*).
- [ ] Título do PR em Conventional Commits (ele vira o commit na `main`).
- [ ] A descrição explica **o quê**, **por quê** e **como testar**.
- [ ] Documentação e ADRs atualizados quando houver decisão nova.
