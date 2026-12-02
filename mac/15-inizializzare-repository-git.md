# 15. Inizializzare il repository Git

Prima di avviare OpenCode, la cartella del progetto deve essere un repository Git con un primo commit sul ramo `main`. Nel terminale integrato di VS Code (va bene anche zsh) esegui:

```bash
git init -b main
git add .
git commit -m "Initial commit"
```

Se `git status` dice che la cartella è già un repository, salta `git init -b main` e esegui solo gli altri due comandi.

Verifica:

```bash
git status -sb
```

Deve comparire `## main` e nessun file in attesa di commit.

Passo successivo: [16-creare-repo-github-pubblico.md](16-creare-repo-github-pubblico.md).
