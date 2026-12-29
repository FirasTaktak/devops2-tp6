# TP6 — Réponses

**Nom Prénom :** Firas Taktak

> Répondez sous chaque question, avec vos mots. Appuyez-vous sur ce que vous avez **observé** (valeurs, captures).

## Partie 1 — La stack de monitoring

**Q1.** Listez les pods du namespace `monitoring` et donnez le rôle de chacun en une ligne (qui expose des métriques, qui les collecte, qui les affiche).

Pods du namespace `monitoring` (capture : `captures/stack-pods.png`) :

- `monitoring-prometheus-node-exporter-…` : expose les métriques de la machine (CPU, RAM, disque) ;
- `monitoring-kube-state-metrics-…` : expose l'état des objets Kubernetes (réplicas, redémarrages) ;
- `prometheus-monitoring-kube-prometheus-prometheus-0` : collecte ces métriques toutes les 30 s et les stocke ;
- `monitoring-grafana-…` : affiche les métriques dans des dashboards ;
- `monitoring-kube-prometheus-operator-…` : configure Prometheus à partir d'objets Kubernetes ;
- `alertmanager-…` : route les alertes, pas utilisé dans ce TP.

cAdvisor n'a pas de pod : il est intégré au kubelet, et expose le CPU et la mémoire de chaque conteneur.

**Q2.** Pourquoi installer cette stack avec un chart Helm plutôt qu'avec des manifests écrits à la main, comme `k8s/` ? Qu'est-ce qu'une *release* ?

La stack compte des dizaines d'objets (Deployments, Services, RBAC, CRDs, ConfigMaps…). Les écrire à la main serait long et fragile. Un chart est un paquet versionné et paramétrable : une seule commande installe tout, et la mise à jour ou la désinstallation se font de la même façon. Une *release* est une installation d'un chart, sous un nom donné (ici `monitoring`), dans un namespace. Helm en garde l'historique : `helm list -n monitoring` affiche la révision 1, en statut `deployed`.

**Q3.** Combien de mémoire la stack de monitoring consomme-t-elle, comparée à l'application `cours` ? Indiquez comment vous l'avez mesuré (Grafana, ou `kubectl top pods -A` après `minikube addons enable metrics-server`).

J'ai mesuré avec Prometheus, en sommant `container_memory_working_set_bytes` par namespace (requête `sum(… {namespace="…", container!=""})`) :

- stack `monitoring` (10 conteneurs) : environ **759 MiB** ;
- application `cours` (4 conteneurs) : environ **303 MiB** (mesure prise avant le test de charge).

La stack consomme donc à peu près deux fois et demie la mémoire de l'application. J'ai bien activé `metrics-server`, mais `kubectl top` n'a pas répondu (`Metrics API not available`) ; la mesure par Prometheus donne le même ordre de grandeur.

## Partie 2 — Prometheus et PromQL

**Q4.** Prometheus *va chercher* les métriques (modèle *pull*). Qu'est-ce qu'une cible (*target*) ? Que signifie une série `up` qui vaut `0` ?

Une cible est une adresse (un `/metrics`) que Prometheus interroge toutes les 30 s. Dans la page *Target health* (capture : `captures/prometheus-targets.png`), `node-exporter`, `kube-state-metrics` et `kubelet` sont **UP**. `up` vaut `0` quand la dernière collecte a échoué : la cible n'a pas répondu. Par exemple `kube-etcd`, `kube-scheduler` et `kube-controller-manager` sont DOWN avec `connection refused`, parce qu'ils n'écoutent que sur la machine elle-même.

**Q5.** Pourquoi `container_cpu_usage_seconds_total` affichée seule est-elle peu lisible ? Que calcule `rate(...[2m])`, et quelle est son unité ici ?

C'est un *counter* : le total de secondes CPU consommées depuis le démarrage du conteneur. Il ne fait que monter, et la valeur brute ne dit rien de la charge actuelle. `rate(…[2m])` calcule la vitesse de montée moyenne sur les deux dernières minutes. Comme le compteur est en secondes CPU, le résultat est en secondes CPU par seconde, c'est-à-dire en **cœurs** : `0.25` veut dire un quart de cœur. Pendant la charge, le front est monté à environ `0.2` cœur par pod, contre `0.01` au repos.

**Q6.** Parmi les requêtes b à e de la partie 2, lesquelles viennent de cAdvisor (via le kubelet), lesquelles de kube-state-metrics ? Quelle différence de nature entre les deux sources ?

- cAdvisor (via le kubelet, `job="kubelet"`) : **b** (mémoire des conteneurs) et **c** (CPU des conteneurs).
- kube-state-metrics : **d** (`kube_pod_container_status_restarts_total`) et **e** (`kube_deployment_status_replicas_available`).

cAdvisor mesure la consommation réelle des conteneurs, sur le nœud. kube-state-metrics ne mesure pas de consommation : il lit l'état des objets dans l'API Kubernetes (combien de réplicas sont disponibles, combien de redémarrages).

**Q7.** À quoi sert le filtre `container!=""` ? Retirez-le d'une requête : qu'est-ce qui change ?

cAdvisor publie aussi des séries au niveau du pod entier, avec un label `container` vide. Ce sont des sommes déjà calculées par ailleurs. Sans le filtre, on les compte deux fois. J'ai vérifié au même instant : la somme de la mémoire du namespace `cours` vaut environ **585 MiB** sans le filtre, contre **290 MiB** avec. Le filtre garde seulement les conteneurs réels.

## Partie 3 — Grafana

**Q8.** D'où Grafana tire-t-il ses données (*Connections → Data sources*) ? Grafana stocke-t-il lui-même les métriques ?

Dans *Connections → Data sources*, Grafana a une source de données **Prometheus** (et une source **Alertmanager**). Grafana ne stocke pas les métriques : à chaque affichage, il envoie des requêtes PromQL à Prometheus et dessine le résultat. Il ne garde que la configuration et la définition des dashboards.

**Q9.** Qu'apporte un dashboard Grafana par rapport à `kubectl get pods` ou `kubectl top pods` ?

`kubectl get pods` et `kubectl top pods` ne donnent qu'une photo à l'instant. Le dashboard garde l'historique et permet de voir l'évolution. Par exemple, sur le panneau *Pods prêts du front* (capture : `captures/grafana-scale.png`), on voit le passage de 2 à 0 puis de 0 à 2, avec l'heure de chaque changement et la durée de l'indisponibilité. Il affiche aussi les `requests` et `limits` à côté de la consommation réelle, sur un même écran.

## Partie 4 — Observer

**Q10.** Pendant la charge, quels pods ont vu leur CPU monter ? Pourquoi Strapi aussi, alors que le script n'interroge que le front ?

Pendant la charge (capture : `captures/grafana-charge.png`), les deux pods du front sont montés à environ `0.18` à `0.22` cœur chacun, et `strapi-…` à environ `0.12` à `0.15` cœur. `postgres-0` est resté autour de `0.04`. Strapi monte aussi, alors que le script ne demande que le front : je pense que le front va chercher ses contenus (les cours) auprès de Strapi à chaque requête, donc chaque page demandée fait travailler Strapi. Je n'ai pas vérifié ce point dans le code du front, c'est une hypothèse.

**Q11.** Les courbes réagissent avec un décalage. D'où vient-il (pensez à l'intervalle de collecte et à la fenêtre de `rate`) ?

Deux effets s'ajoutent. Prometheus ne collecte qu'une fois toutes les 30 s, donc une nouvelle valeur n'apparaît qu'avec jusqu'à 30 s de retard. Ensuite, `rate(…[2m])` fait une moyenne sur deux minutes : la courbe ne monte qu'après que la fenêtre a commencé à voir la hausse. Au total, il faut compter 1 à 2 minutes avant de voir la courbe monter, et autant pour la voir redescendre.

**Q12.** Après `kubectl delete pod` sur un pod du front, pourquoi une **nouvelle** courbe est-elle apparue au lieu que l'ancienne continue ?

Le Deployment `front` veille à garder 2 réplicas : il crée un nouveau pod avec un nouveau nom aléatoire. J'ai supprimé `front-64f979555c-5rkf8` ; il a été remplacé par `front-64f979555c-26sp4`. Prometheus identifie une série par ses labels, et le label `pod` a changé. L'ancienne série n'est plus mise à jour et s'arrête ; la nouvelle démarre. Le nom du pod change, pas le Deployment ni le service.

## Partie 5 — Synthèse

**Q13.** Ce TP observe l'infrastructure (CPU, mémoire, pods), pas le métier du site. Que faudrait-il ajouter pour voir le nombre de pages servies ou les erreurs 500 du front ? Et pour être **prévenu** automatiquement quand le front tombe à 0 pod ? (Citez les objets ou composants concernés.)

- **Métier (pages servies, erreurs 500)** : il faut que le front expose lui-même ses métriques applicatives, par exemple un compteur `http_requests_total` étiqueté par code HTTP, sur un endpoint `/metrics`. Il faut ensuite un **Service** qui pointe vers ce port, et un objet **ServiceMonitor** (CRD de l'operator) pour que Prometheus le scrape. Les erreurs 500 se lisent alors avec `rate(http_requests_total{code="500"}[5m])`.
- **Alerte quand le front tombe à 0 pod** : un objet **PrometheusRule** (CRD de l'operator) contenant une règle du type `kube_deployment_status_replicas_available{deployment="front"} == 0` avec `for: 1m`. Prometheus évalue la règle, puis envoie l'alerte à **Alertmanager**, qui la route vers un canal (mail, Slack…) selon sa configuration. Un probe HTTP (blackbox exporter) peut compléter ce contrôle, pour vérifier que le site répond et pas seulement que les pods existent.
