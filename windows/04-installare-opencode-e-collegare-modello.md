# 4. Installare OpenCode e collegare un modello

OpenCode è l'agente che userai per modificare il progetto. In questo passo lo installi e colleghi un modello.

## Installare OpenCode

Apri il terminale integrato di VS Code (**Ctrl+J**) e incolla il blocco seguente: scarica il file ZIP per Windows nella cartella temporanea, lo estrae in `%LOCALAPPDATA%\Programs\opencode` e aggiunge la cartella al PATH dell'utente.

```powershell
$src = "$env:TEMP\opencode-windows-x64.zip"
$dst = "$env:LOCALAPPDATA\Programs\opencode"
Invoke-WebRequest "https://opencode.ai/update/api/latest/cli/opencode/opencode-windows-x64.zip" -OutFile $src
Expand-Archive $src -DestinationPath $dst -Force
$userPath = [Environment]::GetEnvironmentVariable("Path", "User")
if ($userPath -notlike "*$dst*") { [Environment]::SetEnvironmentVariable("Path", "$userPath;$dst", "User") }
```

Chiudi e riapri VS Code, poi verifica:

```powershell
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

```powershell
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
