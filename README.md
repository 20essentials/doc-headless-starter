# Progetto headless con Wix

Questa guida spiega come preparare un ambiente di sviluppo e creare un progetto web la cui interfaccia viene sviluppata in locale, mentre Wix funge da sistema di gestione dei contenuti e dei servizi.

Il flusso è semplice:

1. Prepari il computer con gli strumenti necessari.
2. Scarichi il progetto e lo colleghi a un repository GitHub.
3. Colleghi il frontend al tuo sito Wix.
4. Utilizzi OpenCode per modificare il progetto in linguaggio naturale.
5. Verifichi il risultato in locale e pubblichi le modifiche con GitHub.

## Come è organizzata la guida

Le istruzioni sono disponibili per i due sistemi operativi supportati:

- [Guida per Windows](windows/01-introduzione.md)
- [Guida per macOS](mac/01-introduzione.md)

Seleziona la versione corretta per il tuo computer. Ogni guida procede passo dopo passo dall'installazione degli strumenti alla pubblicazione del sito.

## Cosa serve

- Un computer con Windows o macOS.
- Un account Wix con permessi da proprietario o collaboratore sul sito.
- Un account GitHub.
- Un account OpenCode (oppure un abbonamento OpenCode Go) per collegare un modello.
- Visual Studio Code e accesso al terminale.
- Connessione a Internet.

Non è necessario conoscere a livello avanzato Git, Node.js o lo sviluppo web per iniziare: i passaggi indicano quali comandi eseguire e quale risultato aspettarsi.

## Strumenti del progetto

| Strumento | A cosa serve |
| --- | --- |
| Wix | Gestisce contenuti, prodotti e servizi accessibili tramite API |
| Visual Studio Code | Permette di aprire, leggere e modificare i file del progetto |
| Git e GitHub | Controllano le versioni e pubblicano il codice |
| Node.js e pnpm | Eseguono il progetto e gestiscono le dipendenze |
| OpenCode | Aiuta a eseguire modifiche e operazioni ripetitive a partire dalle istruzioni |

## Risultato atteso

Al termine della configurazione avrai:

- Il frontend in esecuzione sul tuo computer.
- Il progetto collegato al tuo account Wix.
- Un repository pubblico su GitHub.
- Un sito pubblicato tramite GitHub Actions.
- Un flusso di lavoro per modificare, verificare e pubblicare i cambiamenti.

## Inizia

Apri l'introduzione della guida corrispondente al tuo sistema operativo:

- [Inizia su Windows](windows/01-introduzione.md)
- [Inizia su macOS](mac/01-introduzione.md)
