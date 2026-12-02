# 17. Push iniziale su main

Carica il primo commit sul ramo `main` del repository appena creato:

```bash
git push -u origin main
```

L'opzione `-u` collega il ramo locale a `origin/main`, così i prossimi push potranno usare solo `git push`.

Verifica:

```bash
git status -sb
```

Deve comparire `## main...origin/main`.

Passo successivo: [18-avviare-opencode-e-iniziare-il-progetto.md](18-avviare-opencode-e-iniziare-il-progetto.md).
