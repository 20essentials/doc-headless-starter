# 4. Installare OpenCode e collegare un modello

OpenCode è l'agente che userai per modificare il progetto. In questo passo lo installi e colleghi un modello.

## Installare OpenCode

Apri il terminale integrato di VS Code (**Control + `**) e incolla:

```bash
curl -fsSL https://opencode.ai/v2/install | bash
```

L'installer scarica OpenCode, lo salva in `~/.opencode/bin` e aggiunge quella cartella al PATH nel file `~/.zshrc`.

Per caricare il nuovo PATH chiudi e riapri VS Code (oppure esegui `exec $SHELL` nel terminale). Poi verifica:

```bash
opencode --version
```

Deve comparire un numero, per esempio:

```text
1.18.35
```

Il numero può essere diverso: l'importante è che non compaia un errore. Se `opencode` non viene trovato, chiudi e riapri VS Code e riprova.

## Collegare un modello

Per usare OpenCode scegli una delle due opzioni:

- **OpenCode Go**: abbonamento da 10 $ al mese su https://opencode.ai/docs/console/go.
- **Account gratuito**: registrati su https://opencode.ai/console, poi apri https://opencode.ai/console/account → **Personal API Keys** e crea qui la tua chiave API (`oc_sk_...`).

Apri OpenCode dal terminale (in questa fase puoi farlo anche senza una cartella di progetto: serve solo per collegare il modello):

```bash
opencode
```

![1](../assets/opencode/1.jpg)

Dentro OpenCode usa `/connect` per scegliere il provider e incollare la chiave.

![1](../assets/random/op1.jpg)
![2](../assets/random/op2.jpg)
![3](../assets/random/op3.jpg)

Verifica: il modello scelto compare nella barra di OpenCode e puoi inviare un messaggio di prova. Poi chiudi OpenCode.

![2](../assets/opencode/2.jpg)

Passo successivo: [05-scaricare-ed-estrarre-il-progetto.md](05-scaricare-ed-estrarre-il-progetto.md).
