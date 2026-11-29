# 30. Committare e deployare

Quando la modifica ti soddisfa, scrivi in OpenCode:

```text
/commit-and-deploy
```

Il comando crea il commit delle modifiche, lo carica sul ramo `main` del repository GitHub pubblico creato al passo 16 e avvia il deploy.

Prima di lanciarlo, verifica che i file privati (`.env.local` e `.opencode/opencode.json`) non siano inclusi nel commit: sono ignorati da Git e non vanno condivisi.

![OpenCode con /commit-and-deploy](assets\passi\30-committare-e-deployare.svg)

Verifica: OpenCode mostra l'esito del commit e del push su `main`.

Passo successivo: [31-verificare-esito-e-accesso-github.md](C:\Users\amoil\Desktop\CONFIG-\31-verificare-esito-e-accesso-github.md).
