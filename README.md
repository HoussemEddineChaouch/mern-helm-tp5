# TP5 : Déploiement avec Helm et Argo CD

**Étudiant :** Houssem Eddine Chaouch
**Cluster :** Docker Desktop, Kubernetes v1.34.1. Helm v4.3.3, Argo CD v3.6.7, Traefik v3.8.3.

## Étapes suivies

1. Installation de Helm avec `winget`.
2. Exposition de l'API sous `/api` dans `server/server.js`, construction du client avec `REACT_APP_API_URL=/api`, publication des images `mern-server:1.0` et `mern-client:1.0`.
3. Création de trois charts avec `helm create`, puis adaptation des valeurs (images, ports, sondes, variables d'environnement, Ingress) avec un script.
4. Validation avec `helm lint` (3 charts, 0 échec) et `helm template`.
5. Publication des charts dans ce dépôt.
6. Installation d'Argo CD et de Traefik.
7. Création des applications `mongodb`, `server` et `client` en synchronisation automatique, dans le namespace `mern-app`.
8. Accès à l'application par `http://mern-app.local:8081`.
9. Passage de `replicaCount` de 3 à 5 par un commit Git (`6205ff0`). Argo CD a appliqué le changement : 5/5 réplicas, sans `kubectl scale`.

## Difficultés rencontrées

| Difficulté | Solution |
|---|---|
| La commande Traefik de l'énoncé échoue : `additional properties 'type' not allowed` | Dans la version actuelle du chart, utiliser `--set service.spec.type=ClusterIP` |
| `CreateContainerConfigError` au démarrage d'Argo CD : `secret "argocd-redis" not found` | Attente : le secret a ensuite été créé et les Pods ont démarré |
| Les Pods du serveur ont redémarré 3 fois au début | Ils se sont stabilisés une fois MongoDB prêt (cause probable : image encore en téléchargement) |
| L'API n'était pas sous `/api` | Ajout du préfixe dans `server.js` |

MongoDB est utilisé sans authentification ni volume persistant (cadre du TP).

## Captures

| Fichier | Contenu |
|---|---|
| `01-argocd-apps` | Les trois applications synchronisées |
| `02-resources` | Ressources du namespace `mern-app` |
| `03-app` | Application via l'Ingress |
| `04-git-replicas` | Serveur à 5/5 après le commit |
| `05-server-tree` | Arbre de l'application serveur dans Argo CD |
