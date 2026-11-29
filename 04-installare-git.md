# 4. Installare Git

Nel terminale integrato di VS Code esegui:

```powershell
winget install --id Git.Git -e --source winget
```

Se `winget` non è disponibile, scarica l'installer per Windows da https://git-scm.com/download/win e avvialo lasciando le opzioni predefinite.

Verifica:

```powershell
git --version
```

Git for Windows include anche **Git Bash**, ma non è obbligatorio usarlo: i comandi Git funzionano anche in PowerShell. Se preferisci Git Bash, apri un nuovo terminale con **Ctrl+J**, clicca sulla freccia accanto al `+` e scegli **Git Bash**.

![Terminale con git --version](assets\passi\04-installare-git.svg)

Passo successivo: [05-configurare-identita-git.md](C:\Users\amoil\Desktop\CONFIG-\05-configurare-identita-git.md).
