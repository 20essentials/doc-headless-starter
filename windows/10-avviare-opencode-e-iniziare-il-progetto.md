# 10. Avviare OpenCode e iniziare il progetto

Apri la cartella del progetto in VS Code e avvia OpenCode dal terminale integrato:

```powershell
opencode
```

Dentro OpenCode scrivi:

> L'utente deve attendere che i comandi appariscano; se non compaiono, attendere 30 secondi prima di usare il comando.

```text
/start-init-project
```

Il comando:

- controlla che la versione di Node.js installata sia quella indicata in `.nvmrc`;
- installa le dipendenze e verifica che il progetto sia pronto;
- inizializza Git e crea un repository GitHub **pubblico** con un nome adatto al progetto;
- pubblica il codice sul repository;
- crea il file `metadata.txt` nella radice del progetto con il link del repository GitHub.

Verifica: OpenCode conferma che dipendenze e versione di Node.js sono corrette e mostra il link del repository. Nella cartella del progetto compare `metadata.txt`: aprilo e controlla che contenga il link.

Passo successivo: [11-wix-login.md](11-wix-login.md).
