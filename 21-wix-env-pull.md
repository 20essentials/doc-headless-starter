# 21. Scaricare le variabili del progetto

Nel terminale del progetto esegui:

```powershell
npx wix env pull
```

Il comando crea `.env.local`, il file con i valori del progetto. È ignorato da Git: non condividerlo e non caricarlo nel repository. `.env.example` è solo il modello.

Il file conterrà ad esempio (valori solo dimostrativi):

```dotenv
WIX_CLOUD_PROVIDER="..."
WIX_CLIENT_ID="7a3fa5ad-b54..."
WIX_CLIENT_INSTANCE_ID="2f911b5c-8e...."
WIX_CLIENT_PUBLIC_KEY="-----BEGIN PUBLIC KEY-----
MIIBIjANBgkqhkiG9w....
-----END PUBLIC KEY-----"
WIX_CLIENT_SECRET="a122a8de-...."
```

Verifica: nella cartella del progetto compare `.env.local`. `git status -sb` non lo mostra tra i file da committare.

Passo successivo: [22-copiare-opencode-example-json.md](22-copiare-opencode-example-json.md).
