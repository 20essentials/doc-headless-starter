# 7. Accedere a GitHub

Autenticati nello stesso terminale (zsh):

```bash
gh auth login
```

Rispondi alle domande interattive:

- `GitHub.com` → Invio
- `HTTPS` → Invio
- `Authenticate Git with your GitHub credentials?` → `Y` e Invio: così anche `git push` userà le credenziali di GitHub CLI
- `Login with a web browser` → Invio
- copia il codice una sola volta mostrato nel terminale e premi Invio: si apre il browser, incolla il codice e autorizza

Verifica:

```bash
gh auth status
```

Se hai risposto `N` alla domanda sulle credenziali Git, esegui `gh auth setup-git` prima di fare il primo push.

Passo successivo: [08-installare-pnpm.md](08-installare-pnpm.md).
