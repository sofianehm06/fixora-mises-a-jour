# Fixora — mises à jour

Ce dépôt sert **uniquement** à distribuer les installateurs de **Fixora** (logiciel de caisse et de gestion
pour boutiques de téléphones et accessoires).

Chaque copie installée de Fixora consulte les **Releases** de ce dépôt au démarrage, puis toutes les 6 heures.
Quand une version plus récente est publiée, un bandeau propose au client de la télécharger, puis de
redémarrer pour l'installer. Ses données et son activation sont conservées.

## Contenu

- **Releases** : une par version (`v1.1.0`, `v1.2.0`…), avec l'installateur Windows
  (`Fixora-Setup-x.y.z.exe`), son fichier `.blockmap` et `latest.yml` (lu par Fixora pour savoir quelle est la
  dernière version).
- **Aucun code source** ici : le code reste dans le dépôt privé du logiciel. Ne jamais y ajouter le dossier
  `tools/` (générateur de clés de licence).

## Important

- Ce dépôt doit être **public** : les PC des clients lisent les Releases sans identifiant.
- Les releases sont créées automatiquement par `npm run release` depuis le dépôt du logiciel
  (voir son README, section « Publier une mise à jour »). Ne pas les modifier à la main.

## Vidéos de présentation

Dans le dossier [`videos/`](videos) (textes en darija) :
- [Fixora-presentation.mp4](https://github.com/sofianehm06/fixora-mises-a-jour/raw/main/videos/Fixora-presentation.mp4) : horizontale 16:9, Full HD — Facebook, YouTube
- [Fixora-presentation-vertical.mp4](https://github.com/sofianehm06/fixora-mises-a-jour/raw/main/videos/Fixora-presentation-vertical.mp4) : verticale 9:16 — statut WhatsApp, TikTok, Instagram Reels

## Télécharger Fixora

La dernière version se trouve dans l'onglet **Releases** de ce dépôt.
