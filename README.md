# MailZen — installateurs

Installateurs de **MailZen**, client de messagerie de bureau (IMAP/SMTP) pour Windows et Linux :
plusieurs comptes, réception unifiée, conversations, lecture hors ligne, calendrier et contacts
synchronisables avec Nextcloud (CalDAV/CardDAV), 13 thèmes et un guide intégré.

Les fichiers se trouvent dans l'onglet **[Releases](../../releases)**, une version par livraison
(la plus récente en haut).

## Windows

1. Téléchargez **`MailZenDesktop-win-Setup.exe`** et lancez-le.
2. MailZen s'installe pour l'utilisateur courant (`%LocalAppData%\MailZenDesktop`), sans droits
   administrateur, et crée un raccourci dans le menu Démarrer.

L'installateur n'est pas signé : si Windows SmartScreen affiche « Windows a protégé votre
ordinateur », cliquez sur **Informations complémentaires ▸ Exécuter quand même**.

Version sans installation : **`MailZenDesktop-win-Portable.zip`**, à extraire puis lancer
`MailZen.exe`.

Pour mettre à jour, lancez le `Setup.exe` de la nouvelle version : vos comptes et réglages sont
conservés.

## Linux (x64)

Prérequis : glibc 2.34 ou plus récent et WebKitGTK 4.1 (Ubuntu 22.04+, Zorin OS 17+, Debian 12+,
Fedora 36+…).

```bash
mkdir mailzen && tar -xzf MailZen-linux-x64.tar.gz -C mailzen
cd mailzen && bash installer.sh
```

L'installation se fait sans sudo dans `~/.local/opt/mailzen`, avec une entrée dans le menu des
applications. Désinstallation : `bash ~/.local/opt/mailzen/desinstaller.sh`.

## Contenu d'une version

| Fichier | Rôle |
|---|---|
| `MailZenDesktop-win-Setup.exe` | installateur Windows |
| `MailZenDesktop-win-Portable.zip` | version Windows sans installation |
| `MailZen-linux-x64.tar.gz` | archive Linux + script d'installation |
| `*-full.nupkg`, `*-delta.nupkg`, `RELEASES`, `releases.win.json`, `assets.win.json` | paquets de mise à jour Velopack (utilisés par l'installateur, pas à ouvrir) |

## Vos données

Elles restent sur votre ordinateur : `%APPDATA%\MailZen` sous Windows, `~/.config/MailZen` sous
Linux. Les mots de passe y sont chiffrés. Pour sauvegarder, quittez MailZen (bouton ⏻) et copiez
ce dossier.
