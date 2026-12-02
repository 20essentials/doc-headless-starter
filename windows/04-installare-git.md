# 4. Installare Git

Nel terminale integrato di VS Code esegui:

```powershell
winget install --id Git.Git -e --source winget
```

![1](../assets/random/git-install.jpg)


Se `winget` non è disponibile, scarica l'installer per Windows da https://git-scm.com/download/win e avvialo lasciando le opzioni predefinite.

Verifica:

```powershell
git --version
```

Deve comparire una riga simile a questa:

```text
git version 2.51.0.windows.1
```

Il numero può essere diverso: va bene purché la riga inizi con `git version`. Se compare un errore, chiudi e riapri il terminale, poi riprova.

Git for Windows include anche **Git Bash**, ma non è obbligatorio usarlo: i comandi Git funzionano anche in PowerShell. Se preferisci Git Bash, apri un nuovo terminale con **Ctrl+J**, clicca sulla freccia accanto al `+` e scegli **Git Bash**.

Passo successivo: [05-configurare-identita-git.md](05-configurare-identita-git.md).
