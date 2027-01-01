# Rapport — Lab 5 : serving avec KServe

Travail individuel (Bessem Jennen) · Dataset : german-credit · Modèle : `scoring-model` v11 ·
Seuil de décision servi : 0,3182

## 1. Résumé

Le modèle champion v11 est servi par un InferenceService KServe `scoring-model` en mode Knative
(image `localhost:5001/scoring-api`, passerelle Kourier sur `localhost:30080`, routage par en-tête
`Host`). L'autoscaling est assuré par le KPA de Knative sur le débit (200 requêtes/s par pod cible,
de 0 à 5 pods). À la fin du lab, la version 2.0.0 de l'image, passée par un canary à 10 %, sert
100 % du trafic ; elle renvoie les mêmes prédictions et le même seuil que la 1.0.0.
Écarts par rapport à l'énoncé : le cluster kind du Lab 0 est en Kubernetes 1.30, alors que
Knative 1.23 exige la 1.34 (contournement : variable `KUBERNETES_MIN_VERSION=1.30.0` sur les
déploiements de Knative) ; et l'application des configurations LLM de KServe 0.21 a été rejetée
par un webhook (contrôleurs LLM inutiles ici, mis à 0 réplique à la main, metrics-server installé
manuellement).

## 2. Benchmark de latence

| Run | Requêtes | RPS | P50 (ms) | P95 (ms) | P99 (ms) | Erreurs (%) |
|---|---|---|---|---|---|---|
| run_100 | 44608 | 374.5 | 23 | 220 | 500 | 0.00 |
| run_500 | 85885 | 477.0 | 520 | 1500 | 3300 | 0.05 |
| run_1000 | 84749 | 470.5 | 1500 | 4400 | 11000 | 0.05 |

Point de saturation : le débit plafonne vers 470-480 requêtes/s dès 500 utilisateurs ; passer à
1000 ne fait qu'allonger les files (P50 de 520 ms à 1,5 s, P99 de 3,3 s à 11 s) sans gagner de
débit. Les erreurs (502 Bad Gateway, 0,05 %) apparaissent à partir du run 500. Au run 100, le
P99 de 500 ms et le maximum de 3,7 s viennent des premières secondes, avant l'arrivée de pods
supplémentaires. Précautions : le générateur de charge, le cluster kind et les 5 pods partagent
le même laptop (WSL2) ; Locust a dépassé 90 % de CPU au run 500 (un seul processus), donc ce run
est légèrement sous-estimé ; le run 1000 a été fait avec `--processes 4` et a démarré depuis 0 pod (scale-to-zero), ce qui alourdit ses premières secondes. Le plafond identique
aux deux runs suggère que la limite vient des CPU partagés de la machine plutôt que de Locust
(hypothèse, non vérifiée).

## 3. Scale-up observé

| Run | Pods (max observé) | CPU moyen par pod | Temps pour atteindre ce nombre de pods |
|---|---|---|---|
| run_100 | non relevé | non relevé | non relevé |
| run_500 | 5 (maxReplicas) | non relevé | 4 pods à +26 s, 5 pods à +44 s |
| run_1000 | 5 (maxReplicas) | non relevé | départ à 0 pod : 1 pod à +2 s, 3 pods à +14 s, 4 pods à +25 s, 5 pods à +72 s |

Scale-to-zero : pods à 0 (raison `NoTraffic`) environ 2 minutes après la dernière requête
(délai non chronométré précisément) · démarrage à froid (`curl -w`) : 3,35 s, contre 6,5 ms pour
l'appel suivant.

## 4. Analyse canary

- Répartition observée sur 200 requêtes : 176 × 1.0.0 / 24 × 2.0.0.
- Le split est cohérent avec 90/10 : on attendait 20 réponses pour la v2, on en observe 24
  (12 %), soit un écart d'environ 1 écart-type (racine de 200 × 0,1 × 0,9, soit 4,2).
- Décision : promotion à 100 %. La v2 renvoie le même modèle (v11), le même seuil et les mêmes
  prédictions que la v1, sans erreur pendant le canary ; la révision précédente reste disponible
  pour un retour arrière (`canaryTrafficPercent: 0`). La décision et la commande restent
  manuelles, sans surveillance automatique des métriques.

## 5. Points d'amélioration

- Cible de l'autoscaler : un pod sature vers 95 requêtes/s dans ces mesures, bien en dessous de
  `scaleTarget: 200`. Baisser la cible (environ 80) ou passer à `scaleMetric: concurrency`
  déclencherait le scale-up plus tôt.
- Mesurer sur une machine dédiée : le générateur de charge, le cluster et les pods partagent les
  mêmes CPU.
- Plusieurs workers uvicorn par pod et limites CPU plus larges ; le goulot est HTTP/JSON/Python,
  pas le modèle.
- Le batching augmente fortement le débit utile (voir le bonus ci-dessous).
- En production, garder `minReplicas: 1` aux heures ouvrées pour éviter le démarrage à froid de
  3 s, et automatiser la décision de canary à partir des métriques (modules 6 et 7).

## 6. (Optionnel) Comparatif des serveurs et bonus batch

Comparatif Triton / BentoML (étape 8) : non réalisé. Triton demande une image d'environ 15 Go et
le disque du poste était presque plein.

Bonus batch (`BATCH_SIZE=50`, 20 utilisateurs, 1 minute) : 88,9 requêtes/s × 50 = environ
4 400 prédictions/s (P50 9 ms, P95 33 ms, P99 100 ms, 0 erreur), contre environ 470 en unitaire
au plateau : regrouper les demandes divise le coût par prédiction d'un facteur 9 à 10.
