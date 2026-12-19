# Faro pour Windows

[**Télécharger Faro pour Windows 64 bits**](https://github.com/mehdii000/Faro-Windows/releases/latest/download/Faro-Setup.exe) · [Toutes les versions](https://github.com/mehdii000/Faro-Windows/releases)

Faro permet de suivre le stock de pièces automobiles depuis le PC du magasin. Installez-le sous le compte Windows utilisé au comptoir. Le premier démarrage ouvre un magasin vide et vous demande de choisir un mot de passe. Le guide est disponible dans le menu Démarrer.

**Pour les mises à jour suivantes**, terminez les ventes sur tous les postes et cliquez sur **Mettre à jour** dans Faro. Laissez le PC allumé pendant la sauvegarde et le redémarrage. Reconnectez-vous avec le même mot de passe. Gardez également une copie récente sur un autre disque protégé.

Faro vérifie la signature Ed25519 de chaque mise à jour et le SHA-256 de son programme d’installation. Le fichier EXE ne porte pas de certificat de signature Windows. Avant la première installation, confirmez la provenance et l’empreinte du fichier auprès du responsable. Pour calculer cette empreinte dans PowerShell, depuis le dossier du téléchargement, utilisez `Get-FileHash .\Faro-Setup.exe -Algorithm SHA256`.

Ce dépôt contient les téléchargements et leur mécanisme de publication. N’y déposez jamais de fichier de stock, de sauvegarde, d’identifiants ou de photos privées.
