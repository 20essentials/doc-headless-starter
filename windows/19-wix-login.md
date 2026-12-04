# 19. Accedere a Wix e scaricare le variabili del progetto

Nel terminale del progetto esegui:

```powershell
npx wix login
npx wix env pull
```

`wix login` apre il browser: autorizza l'accesso con l'account Wix che è proprietario o collaboratore del sito indicato in `wix.config.json`. Se devi cambiare account, esegui `npx wix logout` e poi ripeti `npx wix login`.

`wix env pull` crea `.env.local`, il file con i valori del progetto. È ignorato da Git: non condividerlo e non caricarlo nel repository. `.env.example` è solo il modello.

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

Verifica: il terminale conferma l'accesso e nella cartella del progetto compare `.env.local`; `git status -sb` non lo mostra tra i file da committare.

Passo successivo: [20-creare-chiave-api-wix.md](20-creare-chiave-api-wix.md).
