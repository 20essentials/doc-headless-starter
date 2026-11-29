# 1. Introduzione

Questa guida ti accompagna nella configurazione di un **progetto headless Wix**: il sito nella dashboard Wix fornisce contenuti e servizi tramite API, mentre il frontend del progetto gira in locale e viene pubblicato dal repository GitHub. Userai OpenCode per chiedere le modifiche in linguaggio naturale, fare il commit e deployare il sito.

## Cosa installeremo

| Strumento | Serve per |
| --- | --- |
| Visual Studio Code | aprire e modificare i file del progetto |
| Git | creare il repository e usare i comandi Git |
| GitHub CLI (`gh`) | autenticarsi e creare il repository da terminale |
| pnpm | installare Node.js, npm e OpenCode |
| Node.js LTS + npm | installare le dipendenze ed eseguire gli script del progetto |
| OpenCode | l'agente di codice da usare nel progetto |

Se hai già uno di questi strumenti, salta il suo passo e verificalo con il comando di controllo.

## Le fasi della guida

| Fase | Passi | Cosa fai |
| --- | --- | --- |
| Preparazione del PC | 2-12 | installi gli strumenti e verifichi che funzionino |
| Creazione del progetto | 13-18 | scarichi il codice, crei il repository GitHub pubblico e avvii OpenCode |
| Collegamento a Wix | 19-25 | accedi alla dashboard, scarichi le variabili e configuri gli MCP |
| Modifica e deploy | 26-31 | chiedi un cambiamento, lo verifichi e lo pubblichi |

## Due regole da ricordare

- Il repository GitHub deve essere **pubblico**: i repository pubblici hanno minuti illimitati di GitHub Actions, mentre quelli privati nel piano gratuito sono limitati a 2.000 minuti al mese.
- Non condividere né committare `.env.local` e `.opencode/opencode.json`: contengono valori privati del progetto.

Passo successivo: [02-installare-vs-code.md](C:\Users\amoil\Desktop\CONFIG-\02-installare-vs-code.md).
