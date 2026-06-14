Via la ligne de commande (utilisateur actuel)

- Ouvrez Windows Terminal et choisissez Windows PowerShell ou Invite de commandes.

- Saisissez la commande suivante et appuyez sur Entrée :

```
reg add "HKCU\Software\Classes\CLSID\{86ca1aa0-34aa-4e8b-a509-50c905bae2a2}\InprocServer32" /f /ve
```

- Fermez le terminal.

- Redémarrez l’explorateur, déconnectez-vous/reconnectez-vous ou redémarrez le PC.