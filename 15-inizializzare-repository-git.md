# 15. Inizializzare il repository Git

Prima di avviare OpenCode, la cartella del progetto deve essere un repository Git con un primo commit sul ramo `main`. Nel terminale integrato di VS Code (va bene anche PowerShell) esegui:

```powershell
git init -b main
git add .
git commit -m "Initial commit"
```

Se `git status` dice che la cartella è già un repository, salta `git init -b main` e esegui solo gli altri due comandi.

![Terminale con git init e primo commit](assets\passi\15-inizializzare-repository-git.svg)

Verifica:

```powershell
git status -sb
```

Deve comparire `## main` e nessun file in attesa di commit.

Passo successivo: [16-creare-repo-github-pubblico.md](C:\Users\amoil\Desktop\CONFIG-\16-creare-repo-github-pubblico.md).
