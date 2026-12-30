# OpenPost

Planificateur de publications auto-hébergé : on écrit une fois, on adapte par compte, on programme.

- Base PostgreSQL 17 et médias dans `${APP_DATA_DIR}/data` (sauvegardés par Runtipi).
- Les inscriptions se ferment d'elles-mêmes après le premier compte : créez-le dès l'installation.
- Bluesky et Mastodon se branchent sans application développeur. Threads, LinkedIn et Facebook Pages demandent une application développeur et une adresse publique en HTTPS.
- Les identifiants des applications développeur vont dans `user-config/<catalogue>/openpost/app.env`, jamais dans ce dépôt.

Source : https://github.com/getopenpost/openpost
