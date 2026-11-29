# 16. Creare il repository GitHub pubblico

Crea il repository su GitHub, pubblico e collegato alla cartella locale:

```powershell
gh repo create <nome-repo> --public --source=. --remote=origin
```

Sostituisci `<nome-repo>` con il nome che vuoi dare al repository.

Il repository deve essere **pubblico**: i repository pubblici hanno minuti illimitati di GitHub Actions, mentre quelli privati nel piano gratuito sono limitati a 2.000 minuti al mese.

![Terminale con gh repo create e git remote -v](assets\passi\16-creare-repo-github-pubblico.svg)

Verifica:

```powershell
git remote -v
```

Deve comparire `origin` con l'URL del nuovo repository.

Passo successivo: [17-push-iniziale-su-main.md](C:\Users\amoil\Desktop\CONFIG-\17-push-iniziale-su-main.md).
