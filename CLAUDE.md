# CLAUDE.md

Ce fichier guide les agents qui travaillent dans ce dépôt.

## Nature du dépôt

Fork de `c-premus/mcp-gate` : reverse proxy OAuth 2.1 pour serveurs MCP
(RFC 9728 Protected Resource Metadata, validation JWT, authentification
déléguée à un serveur d'autorisation externe). Remotes : `origin` (le fork),
`upstream` (le projet d'origine).

- Les divergences avec l'upstream sont tracées dans `docs/local-patches.md` :
  une entrée par patch (version `vX.Y.Z+vocsap.N`, fichiers touchés,
  justification, statut de PR upstream). Toute nouvelle divergence y ajoute
  une entrée.
- Politique : minimiser la divergence. Patcher dans le fork seulement quand la
  configuration par variables d'environnement ne peut pas exprimer le
  comportement voulu, ou quand un bug bloque l'interopérabilité.
- `main` est un tag upstream (`vX.Y.Z`) plus les patches locaux, posés en
  commits distincts au-dessus. Une resynchronisation part du nouveau tag
  upstream et y rejoue ces commits. L'ancienne lignée, bâtie sur un
  historique upstream réécrit depuis, est conservée dans
  `archive/main-v0.16`.

## Commandes

```bash
go build -o mcp-gate ./cmd/mcp-gate          # build
go test -race ./...                          # suite complète (CI : seuil de couverture 70 %)
go test -race -run TestName ./internal/auth  # un seul test
golangci-lint run ./...                      # lint, config .golangci.yml (CI : v2.15.0)
govulncheck -mode=binary ./mcp-gate          # scan de vulnérabilités, comme la CI
```

Version de Go : `toolchain` de `go.mod`, que la CI lit (`go-version-file`).
La directive `go` n'est qu'un plancher de langage. Le dashboard Grafana (`docs/grafana/dashboard.json`) est généré
depuis `grafana/src/` (TypeScript), pas édité à la main.

## Architecture

Un seul binaire, `cmd/mcp-gate/main.go` : `loadConfig()` lit toute la
configuration depuis l'environnement (aucun fichier de config), `run()`
assemble les handlers.

- Routes : métadonnées RFC 9728 sous `/.well-known/oauth-protected-resource`,
  à la racine et en variante avec suffixe de chemin (`internal/metadata`),
  `GET /healthz`, et `/` qui passe par le middleware JWT (`internal/auth`)
  puis le reverse proxy vers `UPSTREAM_URL` (`internal/proxy`, qui retire les
  en-têtes d'authentification).
- Chaîne de middlewares, de l'extérieur vers l'intérieur : `otelhttp` (traces,
  `internal/otel`) → `realip` (IP client derrière `TRUSTED_PROXIES`) →
  `metrics` (Prometheus) → rate limit (`internal/ratelimit`, en mémoire ou
  Redis) → limiteur de connexions concurrentes → en-têtes de sécurité →
  `origin` (contrôle optionnel de l'en-tête `Origin`, `ALLOWED_ORIGINS`) → mux.

Conventions (`CONTRIBUTING.md`) : stdlib uniquement pour HTTP, `log/slog` en
paires clé-valeur, tests table-driven à côté du code, Conventional Commits
(le sujet alimente `CHANGELOG.md`).

## Agent skills
<!-- setup-matt-pocock-skills: 1.3.1 -->

### Issue tracker

Les issues vivent dans un tracker local au poste (les Issues GitHub sont désactivées sur ce fork). See `docs/agents/issue-tracker.md` (non versionné).

### Triage labels

Les cinq rôles canoniques, libellé identique au nom (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context : `GLOSSARY.md` et `docs/adr/` à la racine, créés au besoin. See `docs/agents/domain.md`.

<!-- project-bootstrap:traceability visibility=public -->
## Traçabilité (dépôt public)

Tout ce qui est commité, poussé, commenté ou documenté ici est lisible, indexé
et archivé par des tiers, y compris après suppression.

- **Anonymisation** : aucun nom de personne, pseudo, adresse mail, nom de
  machine, IP ou hôte interne, chemin absolu contenant un nom d'utilisateur, nom
  d'outil ou de service privé, identifiant de mémoire, de carte, de spec ou de
  session. La règle vaut pour le code, les commentaires, les messages de commit,
  les docs, les fixtures et les captures. Exemples génériques à la place :
  `example.com`, `/path/to/project`, `user@example.com`.
- **Messages de commit** : le changement et sa raison, en termes du projet.
  Une issue ou une PR publique de ce dépôt peut être citée ; une session, un
  agent, un outil interne ou un tracker privé, jamais.
- **Identité git** : les commits portent l'adresse noreply de l'hébergeur
  configurée dans le dépôt, jamais une adresse personnelle.
- **Artefacts de développement hors git** : plans, notes de session, specs de
  travail, brouillons, sorties de sous-agents, payloads JSON, journaux, captures,
  `.scratch/`. Les exclure par `.git/info/exclude`, qui reste local, plutôt que
  par `.gitignore`, qui publie la liste de l'outillage. Restent versionnés : le
  code, les tests, la doc utilisateur et les ADR rédigés sans référence interne.
- **Consignes propres au poste** : dans `CLAUDE.local.md`, non versionné. Ce
  fichier-ci est public et suit les règles ci-dessus.
- **Avant chaque push** : relire `git diff --cached` à la recherche de noms,
  chemins et hôtes ; `gitleaks` sur la plage poussée.
<!-- /project-bootstrap:traceability -->

<!-- project-bootstrap:doc-languages primary=en translations=none -->
## Langue de la documentation

La documentation produit s'écrit en **anglais** : `README.md`,
`CONTRIBUTING.md`, `SECURITY.md`, `CHANGELOG.md`, `docs/setup.md` et
`docs/local-patches.md`. Un document produit rédigé dans une autre langue se
traduit avant d'être commité.

Hors périmètre : ce fichier, `docs/agents/`, les ADR, le code, ses commentaires
et les messages de commit.
<!-- /project-bootstrap:doc-languages -->
