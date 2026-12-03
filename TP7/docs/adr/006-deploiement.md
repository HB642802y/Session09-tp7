# ADR 006 · Déploiement de MaintAI

## Contexte

Le poste de déploiement doit pouvoir exécuter l’API et Streamlit avec Docker Compose. Chaque version doit être accompagnée du modèle et du jeu de données qui ont servi à sa validation.

## Décision

GitHub Actions publie l’image de chaque tag de version dans GHCR et conserve le modèle et le dataset dans l’artefact `maintai-modele` du même run. Le poste de déploiement monte ces fichiers en lecture seule et utilise `MAINTAI_IMAGE` dans `.env` pour sélectionner l’image de l’API et de Streamlit.

Pour revenir à une version précédente, restaurer sa référence d’image et, si les artefacts ont changé, son modèle et son dataset. Relancer Docker Compose, vérifier la version dans `/openapi.json` et confirmer que `/health` indique que le modèle est chargé.

## Conséquences

Le poste de déploiement a besoin de Docker, du fichier Compose, de la configuration locale et des artefacts de la version. La publication dépend des droits d’écriture du workflow sur le package GHCR. Il faut conserver le couple image et artefacts de chaque version à laquelle on souhaite pouvoir revenir.
