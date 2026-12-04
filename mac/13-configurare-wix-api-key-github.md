# 13. Configurare WIX_API_KEY su GitHub

Ora che hai il token di autorizzazione del passo 12, salvalo anche nel repository GitHub: le GitHub Actions lo leggono come secret `WIX_API_KEY`.

Il link del repository è salvato nel file `metadata.txt`, nella cartella del progetto. Il comando `/start-init-project` lo ha creato nel passo 10. Aprilo per leggere l'indirizzo, che sarà simile a:

```text
Repository GitHub: https://github.com/<tuo-account>/<nome-repo>
```

Aggiungi `/settings/secrets/actions` alla fine di quell'indirizzo e aprilo nel browser. In alternativa, dal terminale del progetto puoi mostrare il link con `type metadata.txt` (Windows) o `cat metadata.txt` (macOS).

Vai su **Secrets and variables → Actions**.

Clicca **New repository secret** e inserisci:

- **Name**: `WIX_API_KEY`
- **Secret**: il token MCP Wix copiato nel passo 12

Clicca **Add secret**. Non incollare il token in un file del progetto e non condividerlo: GitHub lo conserva crittografato e non lo mostra più dopo il salvataggio.

Verifica: `WIX_API_KEY` compare tra i **Repository secrets**.

![2](../assets/random/pasos-github-settings.jpg)


Hai completato la configurazione. Da qui in poi il flusso di lavoro è quello del [passo 2](02-obiettivo-flusso-di-lavoro.md): chiedi le modifiche a OpenCode, verifichi in locale e pubblichi con `/deploy`.
