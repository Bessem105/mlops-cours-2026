# Rapport — Lab 4 : packaging du modèle

Travail individuel (Bessem Jennen) · Dataset : `german-credit` · Modèle : `scoring-model` v11

## 1. Comparatif des tailles

| Image | Taille (`docker inspect`) | Taille disque (`docker images`) | CVE HIGH + CRITICAL |
|---|---|---|---|
| `scoring-api:naive` | 594 Mo | 2,22 Go | 441 (HIGH 436, CRITICAL 5) |
| `scoring-api:optimized` | 125 Mo | 536 Mo | 54 (HIGH 54, CRITICAL 0) |
| `scoring-api:bentoml` | 360 Mo | 1,41 Go | 147 (HIGH 146, CRITICAL 1) |

La première colonne est la mesure utilisée par `make check-m4` (seuil de 500 Mo). La seconde est l'occupation disque
affichée par Docker Desktop. Les deux donnent le même classement : l'image optimisée est environ 4 à 5 fois plus
petite que la naïve.

## 2. Comparatif des latences

Mesures faites avec `packaging/app/benchmark.py` : 1000 appels par backend après 10 appels de chauffe, sur un PC
sous WSL2 (x86_64, Python 3.12.3).

| Backend | P50 (ms) | P95 (ms) | P99 (ms) |
|---|---|---|---|
| sklearn_pipeline | 10.155 | 22.250 | 32.978 |
| onnx_python | 0.158 | 0.371 | 1.628 |
| onnx_batch_100 | 0.752 | 3.379 | 10.016 |

ONNX Runtime est 64 fois plus rapide que le pipeline scikit-learn sur une ligne (P50). Les valeurs absolues sont plus
élevées que celles d'une machine de référence, car la mesure tourne sous WSL2 avec d'autres applications ouvertes.

## 3. Interprétation

- **Pourquoi l'image optimisée est-elle plus petite ?** Elle part de `python:3.12-slim` au lieu de `python:3.12`
  (sans compilateurs ni outils Debian inutiles). Le Dockerfile est multi-stage : les dépendances sont installées dans
  un stage `builder`, et seul le dossier `/deps` est copié dans l'image finale. Elle n'embarque ni MLflow, ni
  scikit-learn, ni skl2onnx, seulement ce qu'il faut pour exécuter le graphe ONNX. Une liste blanche
  `.dockerignore` empêche de copier `.git`, `data/` et `.env`.
- **Pourquoi ONNX est-il plus rapide que scikit-learn ?** Pour une seule ligne, le temps du pipeline scikit-learn est
  dominé par un surcoût fixe : validation du DataFrame, sélection des colonnes par nom, un appel Python par
  transformateur. ONNX Runtime exécute un graphe déjà compilé en C++, sans ce surcoût, et l'API construit ses
  entrées avec numpy plutôt que pandas.
- **Que montrent les scans ?** Trivy trouve 441 CVE dans l'image naïve (dont 5 CRITICAL), contre 54 dans
  l'optimisée (aucune CRITICAL) : une image plus petite expose moins de paquets, donc moins de failles.
  L'image BentoML (147 CVE) se situe entre les deux. ModelScan ne trouve rien sur `model.onnx`, mais il ne le lit
  pas (1 fichier ignoré) : ONNX est sûr par construction (un graphe déclaratif, sans code), pas parce qu'il a été
  analysé. Sur le pickle piégé de démonstration, ModelScan signale 1 problème CRITICAL (`system` du module `posix`),
  ce qui montre pourquoi on évite le pickle pour un modèle d'origine non maîtrisée.

## 4. Choix recommandé

L'image `scoring-api:optimized` (FastAPI + ONNX Runtime) est la plus adaptée à la production pour ce cas d'usage :
c'est la plus petite (125 Mo), celle qui a le moins de CVE (54 HIGH, aucune CRITICAL), elle tourne en utilisateur
non-root (`uid=10001`), elle démarre sans accès réseau ni MLflow, et sa latence est la plus faible (0,16 ms contre
10 ms pour scikit-learn). Son schéma d'entrée est généré depuis `dataset.yaml`, donc elle fonctionne pour un autre
dataset sans changer le code. L'image BentoML apporte des fonctions de packaging pratiques, mais elle est plus
lourde, a plus de CVE et exécute le pipeline scikit-learn, donc le modèle est un pickle. L'image naïve ne doit jamais
être déployée : elle tourne en root et embarque tout le dépôt, `.env` compris.

## 5. Pistes d'amélioration

- Quantifier le modèle ONNX en INT8 (peu utile ici : le modèle fait 11 Ko, mais intéressant pour une forêt aléatoire).
- Utiliser une image distroless pour retirer le shell et les paquets Debian restants, et donc réduire encore les CVE.
- Retirer pandas de l'image (75 Mo de dépendances) en n'utilisant que numpy, et compiler sans fichiers `.pyc`.
- Épingler aussi les dépendances transitives (fichier de verrouillage) pour des builds reproductibles.
- Automatiser le scan Trivy dans la CI/CD (Module 6) et échouer si une CVE CRITICAL est trouvée.
- Précharger le modèle dans un Init Container, et lancer plusieurs workers uvicorn pour absorber la charge.
