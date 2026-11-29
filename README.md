# Guida passo passo: progetto headless Wix

Configura un progetto headless Wix: la dashboard Wix fornisce contenuti e servizi tramite API, il frontend gira in locale e viene pubblicato da GitHub. OpenCode è l'agente che chiede e applica le modifiche.

![Architettura del progetto headless](assets\introduzione\architettura-headless.svg)

## Indice

### 1. Introduzione

1. [01-introduzione.md](C:\Users\amoil\Desktop\CONFIG-\01-introduzione.md) — panoramica, strumenti e regole da ricordare

### 2. Preparazione del PC

2. [02-installare-vs-code.md](C:\Users\amoil\Desktop\CONFIG-\02-installare-vs-code.md) — installare l'editor
3. [03-aprire-cartella-e-terminale.md](C:\Users\amoil\Desktop\CONFIG-\03-aprire-cartella-e-terminale.md) — aprire la cartella e il terminale integrato
4. [04-installare-git.md](C:\Users\amoil\Desktop\CONFIG-\04-installare-git.md) — installare Git
5. [05-configurare-identita-git.md](C:\Users\amoil\Desktop\CONFIG-\05-configurare-identita-git.md) — nome ed email per i commit
6. [06-installare-github-cli.md](C:\Users\amoil\Desktop\CONFIG-\06-installare-github-cli.md) — installare `gh`
7. [07-accedere-a-github.md](C:\Users\amoil\Desktop\CONFIG-\07-accedere-a-github.md) — autenticarsi e configurare le credenziali Git
8. [08-installare-pnpm.md](C:\Users\amoil\Desktop\CONFIG-\08-installare-pnpm.md) — installare pnpm
9. [09-installare-node-e-npm.md](C:\Users\amoil\Desktop\CONFIG-\09-installare-node-e-npm.md) — installare Node.js LTS e npm
10. [10-installare-opencode.md](C:\Users\amoil\Desktop\CONFIG-\10-installare-opencode.md) — installare OpenCode
11. [11-collegare-un-modello.md](C:\Users\amoil\Desktop\CONFIG-\11-collegare-un-modello.md) — scegliere il provider e incollare la chiave
12. [12-controllo-finale-requisiti.md](C:\Users\amoil\Desktop\CONFIG-\12-controllo-finale-requisiti.md) — verificare tutti gli strumenti

### 3. Creazione del progetto

13. [13-scaricare-il-progetto.md](C:\Users\amoil\Desktop\CONFIG-\13-scaricare-il-progetto.md) — scaricare lo ZIP da Drive o GitHub
14. [14-estrarre-il-progetto.md](C:\Users\amoil\Desktop\CONFIG-\14-estrarre-il-progetto.md) — estrarre e aprire in VS Code
15. [15-inizializzare-repository-git.md](C:\Users\amoil\Desktop\CONFIG-\15-inizializzare-repository-git.md) — `git init` e primo commit
16. [16-creare-repo-github-pubblico.md](C:\Users\amoil\Desktop\CONFIG-\16-creare-repo-github-pubblico.md) — creare il repository pubblico
17. [17-push-iniziale-su-main.md](C:\Users\amoil\Desktop\CONFIG-\17-push-iniziale-su-main.md) — collegare `main` a `origin`
18. [18-avviare-opencode-e-iniziare-il-progetto.md](C:\Users\amoil\Desktop\CONFIG-\18-avviare-opencode-e-iniziare-il-progetto.md) — `/start-init-project`

### 4. Collegamento a Wix

19. [19-verificare-accesso-wix.md](C:\Users\amoil\Desktop\CONFIG-\19-verificare-accesso-wix.md) — servono i permessi di owner o collaboratore
20. [20-wix-login.md](C:\Users\amoil\Desktop\CONFIG-\20-wix-login.md) — accedere alla dashboard
21. [21-wix-env-pull.md](C:\Users\amoil\Desktop\CONFIG-\21-wix-env-pull.md) — creare `.env.local`
22. [22-copiare-opencode-example-json.md](C:\Users\amoil\Desktop\CONFIG-\22-copiare-opencode-example-json.md) — copiare il modello di configurazione
23. [23-creare-chiave-api-wix.md](C:\Users\amoil\Desktop\CONFIG-\23-creare-chiave-api-wix.md) — ottenere token e ID account
24. [24-configurare-opencode-json.md](C:\Users\amoil\Desktop\CONFIG-\24-configurare-opencode-json.md) — inserire i valori nel file JSON
25. [25-verificare-mcp.md](C:\Users\amoil\Desktop\CONFIG-\25-verificare-mcp.md) — controllare `wix-mcp` e `chrome-devtools`

### 5. Modifica e deploy

26. [26-avviare-il-sito-locale.md](C:\Users\amoil\Desktop\CONFIG-\26-avviare-il-sito-locale.md) — avviare il server su `localhost:4321`
27. [27-chiedere-una-modifica-ad-opencode.md](C:\Users\amoil\Desktop\CONFIG-\27-chiedere-una-modifica-ad-opencode.md) — chiedere un cambiamento in linguaggio naturale
28. [28-verificare-la-modifica-nel-browser.md](C:\Users\amoil\Desktop\CONFIG-\28-verificare-la-modifica-nel-browser.md) — controllare il risultato
29. [29-annullare-ultima-modifica.md](C:\Users\amoil\Desktop\CONFIG-\29-annullare-ultima-modifica.md) — usare `/undo` e `/redo`
30. [30-committare-e-deployare.md](C:\Users\amoil\Desktop\CONFIG-\30-committare-e-deployare.md) — usare `/commit-and-deploy`
31. [31-verificare-esito-e-accesso-github.md](C:\Users\amoil\Desktop\CONFIG-\31-verificare-esito-e-accesso-github.md) — controllo finale

![Fasi della guida](assets\introduzione\fasi-guida.svg)
