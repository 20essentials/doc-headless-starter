# 9. Installare Node.js e npm

Con pnpm installa la versione LTS di Node.js e npm:

```powershell
pnpm runtime set node lts -g
pnpm add -g npm
```

Verifica:

```powershell
node -v
npm -v
```

Devono comparire due righe simili a queste:

```text
v24.22.3
11.5.2
```

I numeri possono essere diversi: l'importante è che compaiano due righe e non un errore.

Passo successivo: [10-installare-opencode.md](10-installare-opencode.md).
