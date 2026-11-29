# 6. Installare GitHub CLI

Sempre nel terminale integrato di VS Code esegui:

```powershell
winget install --id GitHub.cli -e --source winget
gh --version
```

Se `winget` non è disponibile, scarica l'installer Windows da https://cli.github.com/ e installalo normalmente.

Verifica: deve comparire qualcosa come:

```text
gh version 2.103.3 (2026-10-26)
https://github.com/cli/cli/releases/tag/v2.103.3
```

Il numero può essere diverso: va bene purché la prima riga inizi con `gh version`.

Passo successivo: [07-accedere-a-github.md](07-accedere-a-github.md).
