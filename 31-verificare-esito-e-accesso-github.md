# 31. Verificare l'esito e l'accesso a GitHub

Controlla che il commit sia arrivato su GitHub:

```powershell
git log --oneline -1
git status -sb
```

La prima riga deve mostrare il commit del deploy; la seconda deve indicare `## main...origin/main` senza modifiche in sospeso.

Se il push è fallito per un problema di accesso, verifica l'autenticazione:

```powershell
gh auth status
gh auth setup-git
```

Poi ripeti `/commit-and-deploy` in OpenCode.

![Terminale con git log, git status e gh auth status](assets\passi\31-verificare-esito-e-accesso-github.svg)

Verifica: la home page pubblicata mostra la modifica richiesta.

Fine della guida.
