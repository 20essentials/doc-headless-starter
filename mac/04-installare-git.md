# 4. Installare Git

Nel terminale integrato di VS Code esegui:

```bash
xcode-select --install
```

![1](../assets/random/git-install.jpg)


Se preferisci installare Git con Homebrew, esegui `brew install git`. Se `brew` non è disponibile, installa prima Homebrew con il comando ufficiale:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Ti servirà Homebrew anche nei passaggi successivi, per esempio per installare GitHub CLI.

Verifica:

```bash
git --version
```

Deve comparire una riga simile a questa:

```text
git version 2.51.0
```

Il numero può essere diverso: va bene purché la riga inizi con `git version`. Se compare un errore, chiudi e riapri il terminale, poi riprova.

Git è disponibile direttamente nel terminale di macOS, quindi non serve aprire un altro programma per usare i comandi di questa guida. Se hai installato Homebrew, puoi aggiornare Git con `brew upgrade git`.

Passo successivo: [05-configurare-identita-git.md](05-configurare-identita-git.md).
