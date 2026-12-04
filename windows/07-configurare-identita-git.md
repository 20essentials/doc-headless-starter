# 7. Configurare l'identità Git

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

Passo successivo: [08-accedere-a-github.md](08-accedere-a-github.md).
