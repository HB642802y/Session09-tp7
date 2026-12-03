# Compte rendu · TP7 : intégration continue, surveillance et déploiement

**Groupe :** …  ·  **Membres :** …  ·  **Date :** …

> Remplissez chaque partie dans ce fichier, puis rendez-le avec la pull request du TP7.
> Collez les sorties du terminal entre les lignes ``` (trois accents graves).

---

## 1. Mise en place (dans `TP/TP7`)

Où se trouve votre fichier `ci.yml` dans le dépôt (chemin complet depuis la racine) ?

…

Dernière ligne de `python -m pytest` après la mise en place :

```
(collez ici)
```

## 2. Sprint 1 : le fichier ci.yml

Votre fichier `ci.yml` (les deux jobs) :

```yaml
(collez ici)
```

Le premier run de la pull request :

| Question | Réponse |
|---|---|
| lien du run (onglet Actions) | |
| durée | |
| étape en échec | |
| étapes et job « skipped » | |
| tests en échec (journal de l'étape rouge) | |

**Piège.** Avec `ci.yml` resté dans `TP/TP7/.github/workflows/`, que montre l'onglet Actions ? Pourquoi ?

…

Pourquoi ne faut-il pas fusionner une pull request rouge ?

…

## 3. Sprint 2 : surveiller

Trois lignes de `docker compose logs api` :

```
(collez ici)
```

Réponse de `GET /stats` après vos essais :

```
(collez ici)
```

| Relevés envoyés | Commande | Sortie de `python -m maintai.drift` (variable, écart) | Code de sortie |
|---|---|---|---|
| normaux | `simulate --key ...` | | |
| puis plus chauds | `simulate --key ... --hotter 15 --seed 2` | | |

Le run de la pull request après le sprint 2 : lien, durée, résultat.

…

## 4. Sprint 3 : publier et déployer

L’[exécution du tag v0.5.0](https://github.com/HB642802y/Session09-tp7/actions/runs/47102981036) a validé les tests et la construction Docker. La première tentative de publication a reçu `denied` de GHCR. L’artefact `maintai-modele` de ce run a été extrait dans le dossier de déploiement.

La répétition locale avec l’image construite sur ce PC a donné `{"status":"ok","model_loaded":true}` à `http://127.0.0.1:18000/health` et `ok` sur le contrôle Streamlit à `http://127.0.0.1:18501/_stcore/health`. Les 50 prédictions de la simulation chaude ont détecté une dérive sur `temperature_c` seule, avec un écart de 1,48 écart-type et un code de sortie de 1. Les observations depuis un autre PC restent à relever.

Le nom complet de l'image publiée (dernière ligne de l'étape « Publier l'image ») :

```
ghcr.io/hb642802y/maintai:v0.5.0
```

Sur le PC de déploiement (prénom du membre : …), sortie de `docker compose ps` :

```
(collez ici)
```

| Essai, depuis un **autre** PC | Adresse utilisée | Réponse |
|---|---|---|
| `GET /health` | `http://<IP>:8000/health` | |
| l'interface Streamlit | `http://<IP>:8501` | |
| `simulate --url ... --hotter 15` | | |

Sortie de `docker compose exec api python -m maintai.drift` sur le PC de déploiement :

```
(collez ici)
```

Pourquoi l'écart de `temperature_c` est-il plus grand ici qu'au sprint 2, pour des relevés aussi chauds ?

…

Mise à jour puis retour arrière :

| Étape | Valeur de `MAINTAI_IMAGE` | Version affichée dans `/docs` | Durée |
|---|---|---|---|
| version 1 | | | |
| version 2 | | | |
| retour arrière | | | |

Mesures de la répétition locale avec le modèle du tag v0.5.0.

| Étape | Image locale | Version renvoyée par l’API | Durée |
|---|---|---|---|
| Version initiale | `maintai:tp7-local-0.5.0` | 0.5.0 | |
| Mise à jour | `maintai:tp7-local-0.5.1` | 0.5.1 | 4,4 s |
| Retour arrière | `maintai:tp7-local-0.5.0` | 0.5.0 | 4,1 s |

Que faut-il sur le PC de déploiement ? Qu'est-ce qui n'y est **pas** ?

…

## 5. Comparaison : MLflow + Docker + GitHub Actions, Kubeflow, Azure ML

Une page au plus. Complétez le tableau avec la démonstration et vos lectures.

| Critère | Notre chaîne (MLflow, DVC, Docker, Actions) | Kubeflow | Azure ML |
|---|---|---|---|
| Où ça tourne | GitHub Actions pour la CI, Docker Compose sur le poste cible | Cluster Kubernetes | Espace de travail Azure et ressources de calcul |
| Ce qu'il faut installer ou payer | Docker sur le poste cible, ressources CI et stockage | Cluster, stockage et administration | Calcul, stockage et services Azure consommés |
| Suivi des expériences | Paramètres, métriques et artefacts dans MLflow | Expériences, exécutions et artefacts Kubeflow Pipelines | Suivi MLflow dans l’espace de travail |
| Pipeline d'entraînement planifié | GitHub Actions avec un déclencheur planifié à configurer | Exécutions récurrentes de Kubeflow Pipelines | Planification des jobs de pipeline |
| Mise en service du modèle | FastAPI et Streamlit avec Compose, image dans GHCR | KServe sur Kubernetes | Points de terminaison managés en ligne ou batch |
| Surveillance | `/health`, `/stats`, journaux et commande de dérive | Observabilité du cluster et instrumentation du service | Collecte des prédictions et surveillance du modèle à configurer |
| Quand ça vaut la complexité | Petit projet avec une équipe qui exploite un seul déploiement | Plusieurs équipes ou workflows sur un cluster partagé | Besoin de services managés et budget Azure |

Pour MaintAI aujourd'hui, que recommandez-vous, et à partir de quand changeriez-vous d'avis ?

Conserver la chaîne actuelle pour un seul modèle et un seul poste. Réévaluer Kubeflow si plusieurs équipes partagent déjà un cluster et planifient leurs entraînements, ou Azure ML si le projet doit exploiter des endpoints managés et une surveillance centralisée.

[Kubeflow](https://www.kubeflow.org/docs/components/central-dash/overview/) · [Planification Azure ML](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-schedule-pipeline-job) · [Déploiement MLflow sur Azure](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-deploy-mlflow-models) · [Collecte Azure ML](https://learn.microsoft.com/en-us/azure/machine-learning/how-to-collect-production-data)

## 6. Décision : l'ADR 006

Dans `docs/adr/006-deploiement.md` : comment l'image et le modèle arrivent sur le PC de déploiement, et comment revenir en arrière. Résumez en deux phrases :

GitHub Actions publie l’image dans GHCR et conserve le modèle et le dataset dans l’artefact du même run. Pour revenir en arrière, le poste sélectionne l’image précédente dans `.env`, restaure ses artefacts si nécessaire et relance Docker Compose. [ADR 006](docs/adr/006-deploiement.md)

## 7. Questions de compréhension

1. Intégration continue : que vérifie-t-elle, et que ne vérifie-t-elle pas ?
   …
2. Pourquoi l'image n'est-elle publiée que pour un tag `v*`, et pas à chaque push ?
   …
3. Le mot de passe de ghcr.io n'apparaît nulle part dans `ci.yml`. D'où vient-il ?
   …
4. `/health` répond `ok` mais les prédictions sont fausses. Lequel des trois niveaux de surveillance peut le voir ?
   …

## 8. Le rendu Git

- Lien de la pull request : …
- La CI est verte sur la pull request : oui / non
- Le tag `tp7` existe sur GitHub : oui / non
- `git status` avant le commit : `.env`, `models/`, `logs/` ou `data/*.csv` apparaissaient-ils ? oui / non

## 9. Ce qui reste flou

…
