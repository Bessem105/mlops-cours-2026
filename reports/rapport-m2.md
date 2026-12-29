# Rapport comparatif — Kubeflow Pipelines vs Airflow (Lab 2)

**Binôme :** projet en monôme (Bessem Jennen) · **Date :** 2026-12-29 · **Machine :** PC Windows 11, WSL2 Ubuntu 24.04, 8 CPU, 16 Go de RAM (9,7 Go alloués à WSL) ·
**Dataset :** german-credit

## 1. Contexte

J'ai implémenté deux fois le même pipeline de scoring crédit (1000 lignes, 20 variables) en 6 étapes : ingest, validate, prepare, train, evaluate, register. Une fois en composants KFP (`pipelines/components.py` et `scoring_pipeline.py`), une fois en DAG Airflow (`dags/scoring_dag.py`). Dans les deux cas, chaque étape est un pod du cluster kind `mlops-lab` qui lance la même commande que `dvc repro` (`python -m src.<étape>`) dans la même image `localhost:5001/scoring-pipeline:1.0.0`. Le code du Lab 1, `params.yaml`, `dataset.yaml` et le serveur MLflow sont partagés : les runs sont taggués `launched_by=kfp` ou `launched_by=airflow` dans la même expérience. La différence est l'hébergement : KFP tourne dans le cluster, Airflow en Docker Compose sur mon poste.

## 2. Résultats quantitatifs

| Mesure | KFP | Airflow |
|---|---|---|
| Installation de zéro (min) | ≈ 120 (connexion lente : images importées à la main) | ≈ 20 (`make airflow`) |
| Temps jusqu'au premier run réussi (min) | ≈ 180 | ≈ 45 |
| Durée d'un run complet (min) | 2,6 (156 s) | 1,7 (103 s) |
| Relance avec les mêmes paramètres (min) | 2,5 (152 s, avec cache) | 1,7 (pas de cache) |
| Hot-reload : modifier un step et voir le résultat (min) | ≈ 3 (estimé) | ≈ 2 (estimé) |
| Lignes de code propres à l'orchestrateur | 283 (193 + 90) | 71 (+ ≈ 70 dans `stage.py` pour S3 et XCom) |
| Mémoire consommée par l'outil (Go, `docker stats`) | ≈ 3,9 (les 3 nœuds kind, KFP + MLflow + S3 inclus) | ≈ 2,1 (7 conteneurs) |

## 3. Analyse qualitative

### Developer experience

KFP offre des artefacts typés (Dataset, Model, Metrics), des métriques et une matrice de confusion visibles dans l'UI, un lineage en un clic et un test local sans cluster (`SubprocessRunner`, 30 s). Le prix est un code plus long (283 lignes), des imports obligatoires dans les fonctions et un nouveau tag d'image à chaque modification de `src/`. Airflow est plus simple à écrire : le DAG fait 71 lignes et se lit d'un coup. En revanche, il ne transporte aucun fichier : j'ai dû gérer le dossier de travail S3 et les XCom moi-même dans `stage.py`.

### Scaling

Dans les deux cas, une étape est un pod, donc la charge suit le cluster, avec un parallélisme natif possible. KFP ajoute pourtant des pods « driver » par étape, ce qui explique 156 s contre 103 s pour un même travail. Son cache n'a presque rien changé ici (152 s contre 156 s) : les étapes de données durent quelques secondes sur 1000 lignes. Le gain annoncé de 80 % n'existe que pour des étapes lourdes. Airflow n'a pas de cache, mais sa planification (cron) est mature.

### Debugging

Dans KFP, les logs de chaque step sont dans l'UI, mais les pods système (driver, launcher, argoexec) sont à part. Mon premier run est resté bloqué en `Init` parce que trois images système manquaient, et l'UI ne montrait rien d'utile (bandeau « Cannot get MLMD objects ») : seul `kubectl describe pod` m'a donné la cause. Airflow expose l'échec tâche par tâche, avec les logs et les retries de chaque tentative, et il y a moins de couches à comprendre.

## 4. Recommandation

Je choisirais KFP pour une équipe de data scientists sur Kubernetes qui a besoin de lineage d'artefacts, de cache, de métriques par run et de comparaison d'expériences, à condition de disposer d'un cluster capable de porter une quinzaine de déploiements (≈ 4 Go) et de quelqu'un pour l'exploiter. Je choisirais Airflow pour une orchestration plus générale (ETL, planification, dépendances entre systèmes), à condition d'accepter de gérer soi-même le stockage des artefacts. Les deux peuvent se combiner : Airflow planifie, KFP exécute les étapes ML.

## 5. Limites de la comparaison

Je n'ai testé qu'un cluster kind sur un seul poste, avec un dataset de 1000 lignes et un run par mesure, sans répétition ni statistiques. Les temps d'installation sont biaisés par ma connexion lente (≈ 450 Ko/s), et les temps de hot-reload sont estimés, pas chronométrés. La mémoire n'est pas comparable terme à terme : KFP est mesuré avec MLflow et S3 sur les nœuds, Airflow à part. Je n'ai pas testé le parallélisme, ni un cluster managé (GKE), ni le KubernetesExecutor d'Airflow : Airflow tournait en Docker Compose avec CeleryExecutor.
