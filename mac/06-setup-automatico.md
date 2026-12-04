# 6. Installare gli strumenti (setup automatico)

In questo passo installi Git, GitHub CLI, pnpm, Node.js e npm. Su macOS non esiste `winget`: usiamo **Homebrew** come gestore di pacchetti. Prima installi Homebrew una sola volta, poi OpenCode esegue il resto dei comandi.

## Prima parte: installare Homebrew (una sola volta)

Apri il terminale integrato di VS Code nella cartella del progetto (**Control + `**) e, se non hai già Homebrew, incolla questo comando:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Durante l'installazione:

- inserisci la password del Mac quando richiesto (mentre digiti non vedrai i caratteri: è normale);
- se compare una finestra per installare i **Command Line Tools**, clicca **Installa** e attendi;
- l'operazione può richiedere alcuni minuti.

Al termine, aggiungi Homebrew al PATH incollando questo blocco:

```bash
if [ -x /opt/homebrew/bin/brew ]; then
  echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
  eval "$(/opt/homebrew/bin/brew shellenv)"
elif [ -x /usr/local/bin/brew ]; then
  echo 'eval "$(/usr/local/bin/brew shellenv)"' >> ~/.zprofile
  eval "$(/usr/local/bin/brew shellenv)"
fi
```

Verifica:

```bash
brew --version
```

Deve comparire una riga che inizia con `Homebrew`. Se `brew` non viene trovato, chiudi e riapri VS Code e riprova.

> Se hai già Homebrew e `brew --version` funziona, salta questa prima parte.

## Seconda parte: incollare il setup in OpenCode

Assicurati di essere nella cartella del progetto (quella con `package.json`) e avvia OpenCode dal terminale:

```bash
opencode
```

Se compare una richiesta di autorizzazione per eseguire i comandi, approva.

Copia tutto il testo del riquadro seguente e incollalo nel campo di input di OpenCode, poi invia.

```text
# Setup automatico dell'ambiente (macOS)

Sei nella cartella del progetto. Installa gli strumenti di base uno alla volta nel terminale (zsh).
Se un comando fallisce, fermati e riporta l'errore: non continuare.

Regole:
- Non modificare i file del progetto.
- Non eseguire `git config` e non eseguire `gh auth login`: li farà l'utente nei passi successivi.

1. Assicurati che Homebrew sia disponibile. Se `brew` non viene trovato, prova ad attivarlo:
   if ! command -v brew >/dev/null 2>&1; then
     if [ -x /opt/homebrew/bin/brew ]; then eval "$(/opt/homebrew/bin/brew shellenv)"; \
     elif [ -x /usr/local/bin/brew ]; then eval "$(/usr/local/bin/brew shellenv)"; fi
   fi
   Se `brew` continua a non essere disponibile, fermati e chiedi all'utente di installare Homebrew.

2. Installa Git, GitHub CLI e pnpm:
   brew install git gh pnpm

3. Prepara la cartella globale di pnpm e aggiorna il PATH (zsh):
   export PNPM_HOME="$HOME/Library/pnpm"
   export PATH="$PNPM_HOME/bin:$PNPM_HOME:$PATH"
   grep -q 'PNPM_HOME' ~/.zshrc 2>/dev/null || printf '\nexport PNPM_HOME="$HOME/Library/pnpm"\nexport PATH="$PNPM_HOME/bin:$PNPM_HOME:$PATH"\n' >> ~/.zshrc

4. Leggi `.nvmrc` (se esiste) e ricava la versione di Node richiesta. Normalizza il valore
   (togli la `v` iniziale; se è `lts/*` usa `lts`). Se il file non esiste, usa `lts`.
   Chiamala <VERSIONE_NODE> e, nei comandi seguenti, sostituisci <VERSIONE_NODE> con questo valore.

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
