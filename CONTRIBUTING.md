# Guia de Padronização — Gitflow e Contribuição

> Este guia define os padrões de organização Git para todos os repositórios da organização.

---

## 1. Estrutura de Branches

### Branches permanentes

| Branch | Finalidade |
|---|---|
| `main` | Código em produção, sempre estável |
| `staging` | Ambiente de homologação / pré-produção |
| `development` | Integração contínua de features e bugfixes |

### Branches temporárias

| Prefixo | Finalidade | Origem | Destino |
|---|---|---|---|
| `feature/*` | Novas funcionalidades | `development` | `development` |
| `bugfix/*` | Correções identificadas em desenvolvimento | `development` | `development` |
| `hotfix/*` | Correções urgentes em produção | `main` | `main` + `development` |
| `release/*` | Estabilização antes de subir para produção | `development` | `main` |

### Fluxo entre ambientes

```
                ┌─────────────┐          ┌─────────────┐
                │ feature/42  │          │  hotfix/55  │
                └──────┬──────┘          └──────┬──────┘
                       │ PR                     │ PR
                       ▼                        ▼
┌──────────────────────────────────┐    ┌──────────────┐
│          development             │    │     main     │
│  (integração contínua)           │──PR──►  (produção)  │
└──────────────┬───────────────────┘    └──────┬───────┘
               │                               │
               │  sync sob demanda             │  sync hotfix
               ▼                               │
        ┌──────────────┐                       │
        │   staging    │◄──────────────────────┘
        │  (homologação)│
        └──────────────┘
```

**Fluxo principal (com PR obrigatório):**

- **`feature/*` e `bugfix/*` → `development`**: todo código novo entra via Pull Request. Nenhum commit direto.
- **`development` → `main`**: promoção para produção via PR (diretamente ou através de release branch). Gera tag de versão após merge.
- **`hotfix/*` → `main`**: correções urgentes entram direto em `main` via PR, com merge/rebase posterior em `development` para manter sincronismo.

**Fluxo secundário (sem PR obrigatório):**

- **`staging`**: branch de homologação/QA. Atualizada sob demanda a partir de `development` ou `main`, conforme a necessidade de validação. Não participa do fluxo de aprovação — é um ambiente de teste, não um gate de promoção.

---

## 2. Nomenclatura de Branches

### Formato

```
<tipo>/<id-issue>-<descricao-curta>
```

O `<id-issue>` é o número da issue no repositório central de tasks do GitHub Projects.

### Regras

- Tudo em **minúsculas**
- Palavras separadas por **hífen** (`-`)
- **Sem acentos** ou caracteres especiais
- Descrição curta e objetiva (máx. 5 palavras)

### Exemplos

```
feature/42-adicionar-relatorio-mensal
feature/108-exportar-csv-clientes
bugfix/130-corrigir-calculo-taxa
hotfix/55-erro-login-producao
release/1.2.0
```

### Tasks com escopo em múltiplos repos

Uma mesma task pode gerar branches em repos diferentes. A convenção é:

| Repo | Branch |
|---|---|
| backend | `feature/42-adicionar-filtro-api` |
| frontend | `feature/42-adicionar-filtro-ui` |

O **ID da issue** (`#42`) é o elo que conecta as branches ao contexto original da task.

### Evitar

```
Feature/Minha_Nova_Feature     # PascalCase, underscore
fix-bug                        # sem prefixo de tipo
feature/implementar-a-funcionalidade-de-gerar-relatorios-mensais  # muito longo
feature/nova-feature           # sem ID de issue, descrição vaga
```

---

## 3. Padrão de Commit Messages

Seguimos o padrão [Conventional Commits](https://www.conventionalcommits.org/).

### Formato

```
<tipo>(escopo opcional): descrição curta no imperativo
```

- **Tipo**: obrigatório — define a natureza da mudança
- **Escopo**: opcional — identifica o módulo ou contexto afetado
- **Descrição**: no imperativo ("adicionar", "corrigir", "remover"), em português, iniciando com letra minúscula
- **Limite**: 100 caracteres na primeira linha (tipo + escopo + descrição)

### Tipos permitidos

| Tipo | Quando usar |
|---|---|
| `feat` | Nova funcionalidade |
| `fix` | Correção de bug |
| `refactor` | Refatoração sem mudança de comportamento |
| `docs` | Alteração apenas em documentação |
| `style` | Formatação, espaçamento, lint (sem mudança de lógica) |
| `test` | Adição ou ajuste de testes |
| `chore` | Tarefas de manutenção, dependências, configs |
| `ci` | Alterações em CI/CD e pipelines |
| `perf` | Melhoria de performance |
| `build` | Mudanças no sistema de build ou dependências externas |

### Exemplos

```
feat(auth): adicionar validação de dupla verificação no login
fix(relatorios): corrigir filtro de data no export CSV
refactor(auth): unificar lógica de retry em função única
docs: atualizar README com instruções de setup
chore(deps): atualizar dependências do projeto
ci: adicionar step de lint no pipeline
feat(api)!: alterar formato de resposta do endpoint de clientes
```

> O `!` após o escopo indica **breaking change** (ex: `feat(api)!: ...`).

### Corpo do commit (opcional)

Para mudanças complexas, adicionar corpo após uma linha em branco. Use para explicar o **porquê**, não o **o quê**:

```
refactor(auth): unificar lógica de retry em função única

O fluxo anterior duplicava a lógica de retry em três pontos diferentes,
dificultando manutenção e gerando inconsistência no tratamento de erros.

- Centralizar retry em uma única função com backoff exponencial
- Tratar cenário de backend alternativo (WAF)

Refs: org/repo#87
```

### Footer (opcional)

Usado para referenciar issues ou indicar breaking changes:

```
feat(api)!: alterar formato de resposta do endpoint de clientes

BREAKING CHANGE: o campo "nome_completo" foi renomeado para "nome".
Refs: org/repo#42
```

---

## 4. Template de Pull Request

O template padrão para PRs está definido em [`.github/pull_request_template.md`](.github/pull_request_template.md) e é aplicado automaticamente pelo GitHub ao abrir um novo PR em qualquer repositório da organização.

O template inclui seções para: descrição, motivação/contexto, issue relacionada (via `org/repo#N`), tipo de mudança, escopo de impacto entre repos, passos para testar, screenshots, checklist do autor e observações para o reviewer.

---

## 5. Ciclo de Vida de uma Feature

```
1. Identificar a issue no GitHub Projects
   - Anotar o número da issue (ex: #42)
   - Mover o card para "In Progress"

2. Criar branch no repo correto (backend, frontend ou infrastructure)
   $ git checkout development
   $ git pull origin development
   $ git checkout -b feature/42-minha-feature

3. Desenvolver com commits incrementais
   $ git add .
   $ git commit -m "feat(modulo): descrição da mudança"

4. Manter atualizada com development
   $ git fetch origin
   $ git rebase origin/development

5. Abrir Pull Request para development
   - Preencher template completo (incluir org/repo#42)
   - Se a task exige mudança em múltiplos repos, abrir PRs em cada um
     e linkar entre si na seção "Escopo de impacto"
   - Mover card para "In Review"
   - Solicitar review

6. Após aprovação, fazer merge (squash ou merge commit)
   - Deletar a branch remota após merge
   - Mover card para "Done" no GitHub Projects
```

---

## 6. Ciclo de Vida de um Hotfix

```
1. Criar branch a partir de main
   $ git checkout main
   $ git pull origin main
   $ git checkout -b hotfix/55-descricao-do-erro

2. Aplicar correção com commits objetivos

3. Abrir PR para main
   - Após merge em main, criar tag de versão (ex: v1.0.1)
   - Fazer merge/rebase de main em development para sincronizar
```

---

## 7. Regras Gerais

- **Nunca commitar diretamente em `main` ou `development`** — sempre via PR
- **Uma branch por mudança** — não acumular features distintas na mesma branch
- **Deletar branches mergeadas** — manter o repositório limpo
- **Tags de versão** seguem [SemVer](https://semver.org/): `vMAJOR.MINOR.PATCH`
- **Rebase > Merge** para branches de feature (histórico linear)
- **Squash merge** é recomendado para PRs com muitos commits intermediários
- **Atualizar o card** no GitHub Projects ao mudar de etapa
- **PRs pequenos e focados** — mudanças menores são revisadas mais rápido e com mais qualidade
- **Self-review obrigatório** — revise seu próprio diff antes de pedir review

---

## 8. Boas Práticas de Review (Conventional Comments)

Ao revisar PRs, usar prefixos nos comentários para deixar claro a intenção:

| Prefixo | Significado |
|---|---|
| `suggestion:` | Sugestão de melhoria (não bloqueia merge) |
| `issue:` | Problema que precisa ser corrigido (bloqueia merge) |
| `question:` | Dúvida sobre a implementação |
| `nitpick:` | Detalhe menor de estilo ou preferência |
| `praise:` | Elogio — reconhecer código bem escrito |
| `thought:` | Reflexão ou ideia para o futuro (não bloqueia) |

Exemplo:
```
suggestion: Considerar extrair essa lógica para um helper — facilitaria testes unitários.
nitpick: Esse nome de variável poderia ser mais descritivo.
issue: Essa query pode retornar N+1 — precisa de um JOIN ou eager loading.
```

---

## 9. Referência Rápida

| Ação | Comando |
|---|---|
| Criar feature | `git checkout -b feature/42-descricao` |
| Criar bugfix | `git checkout -b bugfix/55-descricao` |
| Criar hotfix (de main) | `git checkout main && git checkout -b hotfix/descricao` |
| Criar release | `git checkout -b release/1.0.0` |
| Tag de versão | `git tag -a v1.0.0 -m "Release 1.0.0"` |
| Deletar branch local | `git branch -d feature/42-descricao` |
| Deletar branch remota | `git push origin --delete feature/42-descricao` |
| Referenciar issue cross-repo | `org/repo#42` no corpo do PR |
