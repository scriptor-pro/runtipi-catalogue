# Catalogue Runtipi personnel

Apps absentes du catalogue officiel de Runtipi. Pour l'ajouter : Runtipi → Réglages → Catalogues d'apps → adresse de ce dépôt.

| App | Dossier |
|---|---|
| OpenPost | `apps/openpost` |

Ce dépôt ne contient aucun secret : les réglages propres à une installation vont dans `user-config` côté serveur.

## Mettre à jour une app

Exemple avec OpenPost (`apps/openpost`) :

1. **Sur le laptop**, dans ce dépôt :
   - `config.json` : changer `version` (ex. `v9.50.0`), augmenter `tipi_version` de 1 (c'est ce nombre qui fait apparaître la mise à jour dans Runtipi) et mettre `updated_at` à l'heure actuelle en millisecondes (`date +%s%3N`).
   - `docker-compose.json` : changer le tag de l'image (ex. `ghcr.io/getopenpost/openpost:v9.50.0`).
   - Lire les notes de version en amont pour repérer les changements cassants, puis faire le commit et l'envoyer sur GitHub.
2. **Sur le serveur, en SSH** : `cd ~/runtipi && sudo ./runtipi-cli appstore update`.
3. **Dans l'interface de Runtipi** : ouvrir l'app → **Mettre à jour**, en gardant la sauvegarde cochée. Les sauvegardes vont dans `~/runtipi/backups/repo-maison/<app>/`.
