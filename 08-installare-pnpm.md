# 8. Installare pnpm

Installa pnpm in PowerShell:

```powershell
Invoke-WebRequest https://get.pnpm.io/install.ps1 -UseBasicParsing | Invoke-Expression
```

Chiudi e riapri il terminale, poi verifica:

```powershell
pnpm -v
```

Se il comando non viene trovato, riapri VS Code e riprova.

![Terminale con pnpm -v](assets\passi\08-installare-pnpm.svg)

Passo successivo: [09-installare-node-e-npm.md](C:\Users\amoil\Desktop\CONFIG-\09-installare-node-e-npm.md).
