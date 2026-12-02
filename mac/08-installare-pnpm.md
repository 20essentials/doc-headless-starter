# 8. Installare pnpm

Installa pnpm nel terminale (zsh):

```bash
curl -fsSL https://get.pnpm.io/install.sh | sh -
```

In alternativa, se hai Homebrew, puoi usare `brew install pnpm`.

Chiudi e riapri il terminale (se il comando non viene ancora trovato, esegui `source ~/.zshrc`), poi verifica:

```bash
pnpm -v
```

Deve comparire un numero, per esempio:

```text
11.1.1
```

Il numero può essere diverso: l'importante è che non compaia un errore. Se il comando non viene trovato, riapri VS Code e riprova.

Passo successivo: [09-installare-node-e-npm.md](09-installare-node-e-npm.md).
