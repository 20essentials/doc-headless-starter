# 24. Configurare opencode.json

Apri `.opencode/opencode.json` e sostituisci i due segnaposto con i valori presi nel passo 23:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "timeout": {
      "startup": 60000,
      "catalog": 60000,
      "execution": 43200000
    },
    "servers": {
      "wix-mcp": {
        "type": "remote",
        "url": "https://mcp.wix.com/mcp",
        "oauth": false,
        "headers": {
          "Authorization": "<il-tuo-token-mcp-wix>",
          "wix-account-id": "<il-tuo-id-account-wix>"
        }
      },
      "chrome-devtools": {
        "type": "local",
        "command": ["npx", "-y", "chrome-devtools-mcp@latest"]
      }
    }
  }
}
```

Lascia il resto del file come nel modello, in particolare `oauth: false` e la voce `chrome-devtools`. Non committare né condividere il token: `.opencode/opencode.json` è ignorato da Git. Il token non va in `.env.local`, perché OpenCode non lo legge.

![File opencode.json con token e ID account](assets\passi\24-configurare-opencode-json.svg)

Passo successivo: [25-verificare-mcp.md](C:\Users\amoil\Desktop\CONFIG-\25-verificare-mcp.md).
