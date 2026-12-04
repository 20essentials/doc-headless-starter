# 6. Installare gli strumenti (setup automatico)

In questo passo installi Git, GitHub CLI, pnpm, Node.js e npm. Lo fa OpenCode per te eseguendo i comandi: devi solo copiare il blocco qui sotto e incollarlo dentro OpenCode.

## Prima di iniziare

Assicurati di aver aperto la cartella del progetto in VS Code (passo 5) e che il terminale integrato sia nella cartella che contiene `package.json`.

Avvia OpenCode dal terminale:

```powershell
opencode
```

Se compare una richiesta di autorizzazione per eseguire i comandi, approva.

## Cosa incollare

Copia tutto il testo del riquadro seguente e incollalo nel campo di input di OpenCode, poi invia.

```text
# Setup automatico dell'ambiente (Windows)

Sei nella cartella del progetto. Installa gli strumenti di base uno alla volta in PowerShell.
Se un comando fallisce, fermati e riporta l'errore: non continuare.

Regole:
- Non modificare i file del progetto.
- Non eseguire `git config` e non eseguire `gh auth login`: li farà l'utente nei passi successivi.

1. Leggi `.nvmrc` (se esiste) e ricava la versione di Node richiesta. Normalizza il valore
   (togli la `v` iniziale; se è `lts/*` usa `lts`). Se il file non esiste, usa `lts`.
   Chiamala <VERSIONE_NODE> e, nei comandi seguenti, sostituisci <VERSIONE_NODE> con questo valore.

2. Installa Git e GitHub CLI:
   winget install --id Git.Git -e --source winget --accept-source-agreements --accept-package-agreements
   winget install --id GitHub.cli -e --source winget --accept-source-agreements --accept-package-agreements

3. Installa pnpm:
   Invoke-WebRequest https://get.pnpm.io/install.ps1 -UseBasicParsing | Invoke-Expression

4. Aggiorna il PATH della sessione corrente:
   $env:Path = [Environment]::GetEnvironmentVariable('Path','Machine') + ';' + [Environment]::GetEnvironmentVariable('Path','User')

5. Installa Node.js <VERSIONE_NODE> e npm:
   pnpm runtime set node <VERSIONE_NODE> -g
   pnpm add -g npm

6. Verifica e mostra l'output:
   git --version
   gh --version
   pnpm -v
   node -v
   npm -v

Se un comando di verifica non viene trovato, chiedi all'utente di chiudere e riaprire VS Code,
poi ripeti solo le verifiche.
```

## Dopo il setup

Quando OpenCode ha finito, chiudi e riapri VS Code, così il terminale vede i nuovi strumenti.

Verifica (dopo aver riaperto VS Code, nel terminale integrato): i comandi `git --version`, `gh --version`, `pnpm -v`, `node -v` e `npm -v` rispondono senza errori.

Passo successivo: [07-configurare-identita-git.md](07-configurare-identita-git.md).
