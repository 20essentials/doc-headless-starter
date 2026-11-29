# 21. Scaricare le variabili del progetto

Nel terminale del progetto esegui:

```powershell
npx wix env pull
```

Il comando crea `.env.local`, il file con i valori del progetto. È ignorato da Git: non condividerlo e non caricarlo nel repository. `.env.example` è solo il modello.

![Terminale con npx wix env pull](assets\passi\21-wix-env-pull.svg)

Verifica: nella cartella del progetto compare `.env.local`. `git status -sb` non lo mostra tra i file da committare.

Passo successivo: [22-copiare-opencode-example-json.md](C:\Users\amoil\Desktop\CONFIG-\22-copiare-opencode-example-json.md).
