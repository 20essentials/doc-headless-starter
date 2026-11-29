# 22. Copiare il modello di opencode.json

OpenCode legge `.opencode/opencode.json`, dentro la cartella del progetto. Il repository contiene solo il modello `.opencode/opencode.example.json`: copialo nel terminale del progetto.

```powershell
cp .opencode/opencode.example.json .opencode/opencode.json
```

Il file copiato è ignorato da Git e non va condiviso.

![Terminale con cp di opencode.example.json](assets\passi\22-copiare-opencode-example-json.svg)

![Il file opencode.json nella cartella .opencode](assets\wix-mcp\opencode-json.jpg)

Verifica: `.opencode/opencode.json` esiste ed è pronto da modificare nel passo 24.

Passo successivo: [23-creare-chiave-api-wix.md](C:\Users\amoil\Desktop\CONFIG-\23-creare-chiave-api-wix.md).
