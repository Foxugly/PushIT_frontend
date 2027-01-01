# Déploiement — PushIT frontend

Push sur `main` → GitHub Actions → S3 + SSM → `/srv/pushit/www/site`. Le modèle, les rôles et la mise en
place initiale sont décrits dans [CLAUDE.md](CLAUDE.md), section « Déploiement » (flotte : OPERATIONS.md §3.11, §3.31).

Vérifier : `curl -I https://pushit.foxugly.com` et une route de la SPA répondent 200.
Revenir en arrière : revert du commit fautif sur `main`, un nouveau déploiement repart.
