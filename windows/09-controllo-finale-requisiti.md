# 9. Controllo finale dei requisiti

Prima di passare al progetto, verifica che tutti gli strumenti rispondano nel terminale integrato:

| Comando | Cosa deve mostrare |
| --- | --- |
| `git --version` | la versione di Git |
| `gh auth status` | l'accesso a `github.com` |
| `pnpm -v` | la versione di pnpm |
| `node -v` | la versione di Node.js del progetto |
| `npm -v` | la versione di npm |
| `opencode --version` | la versione di OpenCode |

Esempio di risultato (i numeri e il nome dell'account possono essere diversi):

```text
git version 2.51.0.windows.1
Logged in to github.com account <il-tuo-account>
pnpm 11.1.1
v24.22.3
11.5.2
1.18.35
```

Se un comando risponde "command not found", chiudi e riapri il terminale, poi riprova.

Passo successivo: [10-avviare-opencode-e-iniziare-il-progetto.md](10-avviare-opencode-e-iniziare-il-progetto.md).
