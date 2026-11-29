# 17. Push iniziale su main

Carica il primo commit sul ramo `main` del repository appena creato:

```powershell
git push -u origin main
```

L'opzione `-u` collega il ramo locale a `origin/main`, così i prossimi push potranno usare solo `git push`.

![Terminale con git push -u origin main](assets\passi\17-push-iniziale-su-main.svg)

Verifica:

```powershell
git status -sb
```

Deve comparire `## main...origin/main`.

Passo successivo: [18-avviare-opencode-e-iniziare-il-progetto.md](C:\Users\amoil\Desktop\CONFIG-\18-avviare-opencode-e-iniziare-il-progetto.md).
