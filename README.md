# Mailvia — installateurs

**MailVia** est un client de messagerie de bureau (IMAP/SMTP) pour Windows et Linux, par
[Via Software](https://via-software.fr) :

- plusieurs comptes, réception unifiée et conversations ;
- lecture hors ligne ;
- calendrier et contacts synchronisables avec Nextcloud (CalDAV/CardDAV) ;
- 13 thèmes et un guide intégré.

Les fichiers se trouvent dans l'onglet **[Releases](../../releases)** : une version par livraison,
la plus récente en haut.

## Windows

1. Téléchargez **`MailViaDesktop-win-Setup.exe`** et lancez-le.
2. MailVia s'installe pour l'utilisateur courant (`%LocalAppData%\MailViaDesktop`), sans droits
   administrateur, et crée un raccourci dans le menu Démarrer.

L'installateur n'est pas signé : si Windows SmartScreen affiche « Windows a protégé votre
ordinateur », cliquez sur **Informations complémentaires ▸ Exécuter quand même**.

Version sans installation : **`MailViaDesktop-win-Portable.zip`**, à extraire, puis lancez
`MailVia.exe`.

Pour mettre à jour, lancez le `Setup.exe` de la nouvelle version : vos comptes et réglages sont
conservés.

## Linux (x64)

Il faut glibc 2.34 ou plus récent et WebKitGTK 4.1 : Ubuntu 22.04+, Zorin OS 17+, Debian 12+,
Fedora 36+…

```bash
mkdir mailvia && tar -xzf MailVia-linux-x64.tar.gz -C mailvia
cd mailvia && bash installer.sh
```

L'installation se fait sans sudo dans `~/.local/opt/mailvia`, avec une entrée dans le menu des
applications. Pour désinstaller : `bash ~/.local/opt/mailvia/desinstaller.sh`.

## Vous utilisiez MailZen ?

MailVia est le nouveau nom de MailZen (jusqu'à la version 2.9.3).

- **Données** : au premier lancement, MailVia reprend automatiquement vos comptes, règles,
  signatures, agenda, contacts et réglages. L'ancien dossier de données reste en place comme
  sauvegarde.
- **Windows** : désinstallez ensuite MailZen dans *Paramètres ▸ Applications*.
- **Linux** : `installer.sh` retire l'ancienne installation pour vous.

## Contenu d'une version

| Fichier | Rôle |
|---|---|
| `MailViaDesktop-win-Setup.exe` | installateur Windows |
| `MailViaDesktop-win-Portable.zip` | version Windows sans installation |
| `MailVia-linux-x64.tar.gz` | archive Linux et son script d'installation |
| `*-full.nupkg`, `*-delta.nupkg`, `RELEASES`, `releases.win.json`, `assets.win.json` | paquets de mise à jour Velopack, utilisés par l'installateur (ne pas les ouvrir) |

## Vos données

Elles restent sur votre ordinateur : `%APPDATA%\MailVia` sous Windows, `~/.config/MailVia` sous
Linux. Les mots de passe y sont chiffrés. Pour sauvegarder, quittez MailVia (bouton ⏻) et copiez
ce dossier.

---

© Via Software. Logiciel propriétaire, tous droits réservés.
