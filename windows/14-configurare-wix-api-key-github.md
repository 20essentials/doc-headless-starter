# 14. Configurare WIX_API_KEY su GitHub

Ora che hai il token di autorizzazione del passo 13, salvalo anche nel repository GitHub: le GitHub Actions lo leggono come secret `WIX_API_KEY`.

Apri le impostazioni del repository:

`https://github.com/<tuo-account>/<nome-repo>/settings`

Vai su **Secrets and variables → Actions**:

`https://github.com/<tuo-account>/<nome-repo>/settings/secrets/actions`

Sostituisci `<tuo-account>` e `<nome-repo>` con i valori del tuo repository.

Clicca **New repository secret** e inserisci:

- **Name**: `WIX_API_KEY`
- **Secret**: il token MCP Wix copiato nel passo 13

Clicca **Add secret**. Non incollare il token in un file del progetto e non condividerlo: GitHub lo conserva crittografato e non lo mostra più dopo il salvataggio.

Verifica: `WIX_API_KEY` compare tra i **Repository secrets**.

![2](../assets/random/pasos-github-settings.jpg)


Hai completato la configurazione. Da qui in poi il flusso di lavoro è quello del [passo 2](02-obiettivo-flusso-di-lavoro.md): chiedi le modifiche a OpenCode, verifichi in locale e pubblichi con `/deploy`.
