# 5. Configurare l'identità Git

Prima di fare qualsiasi commit, configura l'identità che comparirà nei commit. Sostituisci i segnaposto con i tuoi dati reali (è consigliato usare la stessa email dell'account GitHub):

```powershell
git config --global user.name "Il Tuo Nome"
git config --global user.email "la-tua-email@example.com"
```

Verifica:

```powershell
git config --global --list
```

Devono comparire `user.name` e `user.email` con i valori inseriti.

![Terminale con git config --global --list](assets\passi\05-configurare-identita-git.svg)

Passo successivo: [06-installare-github-cli.md](C:\Users\amoil\Desktop\CONFIG-\06-installare-github-cli.md).
