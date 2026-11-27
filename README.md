# MouFlossover

**Range les crossovers entre séries dans Emby.** Quand une histoire se raconte sur plusieurs séries (Chicago Fire, puis Chicago Med, puis Chicago P.D., ou Grey's Anatomy et Station 19, ou les FBI…), chaque série doit contenir **toutes les parties, dans l'ordre**, avec leur titre, leur résumé et leur vignette. C'est indispensable pour tout regarder d'une traite, ou pour copier une saison entière sur une tablette hors connexion.

MouFlossover repère ces épisodes, prépare le rangement, te le montre, et ne fait rien sans ton clic.

## Ce que fait l'appli

1. **Je repère** : les titres de Sonarr (« Reckoning (1) », « (2) », « (3) ») et Wikipédia (pour chaque série de ta bibliothèque) servent à retrouver les épisodes d'un même crossover.
2. **Je prépare** : dans chaque série, l'épisode d'origine reçoit un repère de partie dans son nom (`part1(FIRE)`) et n'est plus surveillé dans Sonarr ; les parties des autres séries sont **copiées** à côté de lui, avec le même numéro d'épisode dans leur nom (`S05E09.part1(FIRE)`, `S05E09.part2(PD)`) pour qu'elles se rangent dans l'ordre sur une tablette, et placées juste avant ou après l'épisode d'origine dans Emby (épisodes spéciaux, balises de position des fiches NFO). Les fiches sont verrouillées et les fichiers regroupés par Emby sont séparés automatiquement.
3. **Tu valides** : « Voir ce qui va changer » détaille chaque action. Rien n'est supprimé. Un journal est gardé : **« Annuler le traitement »** remet tout comme avant.

Les copies sont de vrais fichiers séparés (pas des liens), pour que chaque série reste autonome.

## Captures

| Accueil (ordinateur) | Crossovers bloqués |
|---|---|
| ![Accueil](docs/screenshots/bureau-accueil.png) | ![Bloqués](docs/screenshots/bureau-bloques.png) |

| Téléphone : accueil | Téléphone : plan détaillé |
|---|---|
| ![Accueil mobile](docs/screenshots/mobile-accueil.png) | ![Plan mobile](docs/screenshots/mobile-plan.png) |

Le logo et l'interface prennent les couleurs du skin choisi (vert d'origine, Violet cinéma, Océan, Papier) :

![Skins](docs/screenshots/skins.png)

## Pages

- **Accueil** : crossovers « Prêts à organiser », « Bloqués » (avec la raison en français et quoi faire), « Terminés », « Mis de côté ».
- **⚙️ Réglages** : connexion à Sonarr, dossier des séries, analyse Wikipédia, redémarrage de l'appli.
- **🎨 Apparence** : skins et couleurs au choix, par compte (voir `docs/SKINS.md`). Fournis : *Violet cinéma*, *Océan*, *Papier*.
- **🩺 Journal** : rapport de diagnostic à copier-coller (clés masquées).

## Wikipédia en mémoire

Ce qui est lu sur Wikipédia est gardé dans une petite base SQLite (`data/mouflossover.db`) : les pages sont revérifiées au bout de 30 jours par leur numéro de révision, et seules les pages modifiées sont retéléchargées.

## Installation

Voir [INSTALL.md](INSTALL.md). Même méthode que les autres applis MouFl : dossier `/opt/mouflossover`, service systemd, mise à jour automatique chaque nuit à 5 h. Port **8002**.

## Prérequis

- Sonarr (adresse et clé API) ;
- le dossier des séries d'Emby accessible en écriture depuis le serveur ;
- Python 3.11.

## Version

Version affichée = base manuelle (`BASE_VERSION` dans `app.py`) + nombre de commits + hash court. Voir [CHANGELOG.md](CHANGELOG.md).

## Licence

MIT, voir [LICENSE](LICENSE).


## Comment les crossovers sont repérés

1. **Titres Sonarr** (venus de TheTVDB) : « … (1) », « … (2) » le même jour dans plusieurs séries d'une même famille.
2. **Résumés TheTVDB** (lus via Sonarr, analyse quotidienne) : « The crossover continues on Chicago Med S11E13… », « Part 2 of a crossover with Station 19 ».
3. **Wikipédia en anglais** : les pages de crossover (modèle « Infobox television crossover episode ») donnent série, saison, épisode et rang de chaque partie, parties absentes de votre bibliothèque comprises.
4. **Wikipédia fr** (analyse de toute la bibliothèque, gardée dans une base SQLite).

Chaque carte propose les liens pour vérifier, et ✏️ Corriger permet de changer l'ordre ou de retirer une partie.

## Épisode d'une série absente de la bibliothèque

« ➕ Demander l'épisode manquant » ajoute la série dans Sonarr dans un **dossier de passage** (`STAGING_DIR`, par défaut
`Invites-MouFlossover` à côté du dossier des séries, donc invisible pour Emby), ne surveille que cet épisode, attend son
arrivée puis le range avec le crossover. Rien n'est supprimé : le fichier reste en place (lien dur, donc le partage
qBittorrent continue) et la série invitée reste dans Sonarr sans épisode surveillé.

## Crossover ajouté à la main

Le bouton « ➕ Ajouter » décrit un crossover que la détection automatique n a pas vu : on choisit les séries, saisons et épisodes dans l ordre. Pour un crossover sur un seul épisode (des personnages d une autre série y apparaissent, sans suite), on ajoute l autre série comme « repère » : l épisode y est copié juste avant l épisode repère. Un crossover manuel remplace toute détection automatique qui touche les mêmes épisodes et peut être supprimé tant qu il n est pas rangé.
