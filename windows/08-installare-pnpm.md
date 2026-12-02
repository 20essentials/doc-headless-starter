# 8. Installare pnpm

Installa pnpm in PowerShell:

```powershell
Invoke-WebRequest https://get.pnpm.io/install.ps1 -UseBasicParsing | Invoke-Expression
```

Chiudi e riapri il terminale, poi verifica:

```powershell
pnpm -v
```

Deve comparire un numero, per esempio:

```text
11.1.1
```

Il numero può essere diverso: l'importante è che non compaia un errore. Se il comando non viene trovato, riapri VS Code e riprova.

Passo successivo: [09-installare-node-e-npm.md](09-installare-node-e-npm.md).
