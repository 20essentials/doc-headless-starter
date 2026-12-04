# 1. Introduzione

Questa guida ti accompagna nella configurazione di un **progetto headless Wix** su macOS: il sito nella dashboard Wix fornisce contenuti e servizi tramite API, mentre il frontend del progetto gira in locale e viene pubblicato dal repository GitHub. Userai OpenCode per chiedere le modifiche in linguaggio naturale, fare il commit e deployare il sito.

## Cosa installeremo

| Strumento | Serve per |
| --- | --- |
| Visual Studio Code | aprire e modificare i file del progetto |
| OpenCode | l'agente di codice con cui lavorerai |
| Homebrew | installare gli strumenti da terminale su macOS |
| Git e GitHub CLI (`gh`) | creare il repository e pubblicarlo |
| pnpm, Node.js e npm | installare le dipendenze ed eseguire il progetto |

Git, GitHub CLI, pnpm, Node.js e npm vengono installati automaticamente da OpenCode nel passo 6, dopo aver installato Homebrew una sola volta.

## Le fasi della guida

| Fase | Passi | Cosa fai |
| --- | --- | --- |
| Flusso di lavoro | 2 | guardi come lavorerai ogni giorno con OpenCode |
| Preparazione del Mac | 3-9 | installi gli strumenti, colleghi il modello e verifichi che tutto funzioni |
| Progetto e GitHub | 10 | avvii OpenCode e inizi il progetto: il comando crea anche il repository GitHub e pubblica il codice |
| Collegamento a Wix | 11-13 | colleghi il sito Wix e configuri la chiave API |

Passo successivo: [02-obiettivo-flusso-di-lavoro.md](02-obiettivo-flusso-di-lavoro.md).
