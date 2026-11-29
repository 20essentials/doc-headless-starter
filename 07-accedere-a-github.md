# 7. Accedere a GitHub

Autenticati nello stesso terminale (PowerShell o Git Bash, come preferisci):

```powershell
gh auth login
```

Rispondi alle domande interattive:

- `GitHub.com` → Invio
- `HTTPS` → Invio
- `Authenticate Git with your GitHub credentials?` → `Y` e Invio: così anche `git push` userà le credenziali di GitHub CLI
- `Login with a web browser` → Invio
- copia il codice una sola volta mostrato nel terminale e premi Invio: si apre il browser, incolla il codice e autorizza

Verifica:

```powershell
gh auth status
```

Se hai risposto `N` alla domanda sulle credenziali Git, esegui `gh auth setup-git` prima di fare il primo push.

![Terminale con gh auth login e gh auth status](assets\passi\07-accedere-a-github.svg)

Passo successivo: [08-installare-pnpm.md](C:\Users\amoil\Desktop\CONFIG-\08-installare-pnpm.md).
