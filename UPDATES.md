# Publication des mises à jour RL Companion

Ce dépôt contient les distributions publiques, sans code source applicatif, données de joueurs ni secrets.

## Paquets

Chaque release stable `vX.Y.Z` doit contenir les fichiers issus de la même compilation :

- `RL-Companion-X.Y.Z-x64-setup.exe` et sa signature `.sig` ;
- `RL-Companion-X.Y.Z-portable.exe` et sa signature `.sig` ;
- `latest.json` ;
- `SHA256.json` ;
- `release-notes.md`.

`latest.json` référence deux cibles distinctes : `windows-x86_64-nsis` et `windows-x86_64-portable`. Les signatures incluent la version signée. Le client vérifie la signature avec la clé publique intégrée avant l’installation. Ne jamais substituer le paquet portable à celui de l’installateur.

La compilation locale produit ces fichiers. Préparer une release en brouillon, joindre tous les fichiers, puis publier comme release stable. Ne pas modifier les paquets d’une version déjà publiée : produire une nouvelle version.

## Première installation

Le mécanisme intégré démarre avec la version 1.5.7. Les versions 1.5.6 et antérieures nécessitent un premier remplacement ou une première installation manuelle.

## Clés et signatures

La clé privée reste hors du dépôt et doit être sauvegardée de manière sécurisée. Ne publier aucun fichier de clé privée, token GitHub ou identifiant Epic. Une signature de mise à jour Tauri est distincte d’une signature de code Windows Authenticode.
