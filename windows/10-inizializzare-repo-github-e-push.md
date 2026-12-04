# 10. Creare il repository GitHub e fare il primo push

Ora la cartella del progetto deve diventare un repository Git e deve essere pubblicata su GitHub.

## Inizializzare il repository Git

Nel terminale integrato di VS Code (va bene anche PowerShell) esegui:

```powershell
git init -b main
git add .
git commit -m "Initial commit"
```

Se `git status` dice che la cartella è già un repository, salta `git init -b main` ed esegui solo gli altri due comandi.

Verifica:

```powershell
git status -sb
```

Deve comparire `## main` e nessun file in attesa di commit.

## Creare il repository GitHub pubblico

Crea il repository su GitHub, pubblico e collegato alla cartella locale:

```powershell
gh repo create <nome-repo> --public --source=. --remote=origin
```

Sostituisci `<nome-repo>` con il nome che vuoi dare al repository.

Il repository deve essere **pubblico**: i repository pubblici hanno minuti illimitati di GitHub Actions, mentre quelli privati nel piano gratuito sono limitati a 2.000 minuti al mese.

Verifica:

```powershell
git remote -v
```

Deve comparire `origin` con l'URL del nuovo repository.

## Push iniziale su main

Carica il primo commit sul ramo `main` del repository appena creato:

```powershell
git push -u origin main
```

L'opzione `-u` collega il ramo locale a `origin/main`, così i prossimi push potranno usare solo `git push`.

Verifica:

```powershell
git status -sb
```

Deve comparire `## main...origin/main`.

Passo successivo: [11-avviare-opencode-e-iniziare-il-progetto.md](11-avviare-opencode-e-iniziare-il-progetto.md).
