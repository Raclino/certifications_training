# KCNA - Section 2 : Cloud Native Architecture Fundamentals

## 1. Cloud Native Architecture

Le Cloud Native vise à construire des applications scalables, résilientes, faiblement couplées, observables et facilement administrables.

Principes fondamentaux :

- **Microservices** : services déployables et scalables indépendamment.
- **Immutable Infrastructure** : remplacer les composants plutôt que les modifier.
- **Declarative Configuration** : décrire l'état souhaité plutôt que les actions à exécuter.
- **Self-Healing** : rétablir automatiquement l'état souhaité après une défaillance.
- **Service Discovery** : découvrir dynamiquement les services.
- **Load Balancing** : répartir la charge entre plusieurs instances.

Une application hébergée dans le cloud n'est pas nécessairement Cloud Native (ex : Lift and Shift).

### CI/CD

- **Continuous Integration** : intégration, build et tests automatisés.
- **Continuous Delivery** : application prête à être déployée en production.
- **Continuous Deployment** : déploiement automatique en production.

## 2. Autoscaling

- **Scalability** : capacité à supporter une augmentation de charge.
- **Elasticity** : adaptation dynamique des ressources à la demande.

### Types de scaling

| Type                | Description                            |
| ------------------- | -------------------------------------- |
| Horizontal (Out/In) | Ajouter ou supprimer des instances     |
| Vertical (Up/Down)  | Modifier les ressources d'une instance |

### Stratégies de scaling

| Stratégie  | Description                    |
| ---------- | ------------------------------ |
| Reactive   | Réagir aux métriques actuelles |
| Scheduled  | Suivre un calendrier prédéfini |
| Predictive | Anticiper la charge future     |

### Kubernetes Autoscaling

| Outil                           | Responsabilité                           |
| ------------------------------- | ---------------------------------------- |
| HPA (Horizontal Pod Autoscaler) | Nombre de Pods                           |
| VPA (Vertical Pod Autoscaler)   | Ressources CPU/RAM des Pods              |
| Cluster Autoscaler              | Nombre de Nodes                          |
| KEDA                            | Scaling basé sur des événements externes |

HPA et Cluster Autoscaler sont complémentaires : le premier augmente le nombre de Pods, le second ajoute les Nodes nécessaires pour les héberger.

KEDA permet notamment de scaler des consommateurs selon le nombre de messages présents dans une queue (RabbitMQ, Kafka, SQS...).

## 3. Serverless

Modèle dans lequel la gestion de l'infrastructure est déléguée à une plateforme.

- **FaaS (Function as a Service)** : exécution de fonctions déclenchées par des événements (ex : AWS Lambda).
- **Scale to Zero** : réduction du nombre d'instances à zéro en l'absence de demande.
- **Cold Start** : latence liée au démarrage d'une nouvelle instance.

### Knative

Plateforme Serverless sur Kubernetes.

- **Serving** : déploiement, gestion du trafic, autoscaling et Scale to Zero.
- **Eventing** : production, consommation et routage des événements.

## 4. Community and Governance

La **CNCF (Cloud Native Computing Foundation)** fait partie de la Linux Foundation. Elle soutient les projets open source de l'écosystème Cloud Native.

### Project Maturity Levels

| Niveau     | Description                      |
| ---------- | -------------------------------- |
| Sandbox    | Projet émergent                  |
| Incubating | Adoption et maturité croissantes |
| Graduated  | Projet mature, largement adopté  |
| Archived   | Projet archivé                   |

Exemples de projets Graduated : Kubernetes, Prometheus, Helm, containerd, Envoy.

### Crossing the Chasm

Modèle d'adoption technologique :

- Innovators (2,5 %)
- Early Adopters (13,5 %)
- Early Majority (34 %)
- Late Majority (34 %)
- Laggards (16 %)

Le Chasm représente la difficulté à passer des Early Adopters à l'Early Majority.

### Governance

- **Governing Board** : stratégie, budget et gouvernance générale.
- **TOC (Technical Oversight Committee)** : gouvernance technique et évaluation des projets.
- **TAG (Technical Advisory Group)** : expertise technique par domaine.

## 5. Cloud Native Personas

| Rôle              | Responsabilité                          |
| ----------------- | --------------------------------------- |
| Software Engineer | Développement applicatif                |
| DevOps            | Collaboration Dev/Ops et automatisation |
| SRE               | Fiabilité des systèmes                  |
| CloudOps          | Exploitation des infrastructures cloud  |
| DevSecOps         | Intégration de la sécurité au SDLC      |
| Platform Engineer | Plateformes internes et self-service    |
| Cloud Architect   | Conception des architectures cloud      |
| Data Engineer     | Pipelines et infrastructures de données |

### SRE

- **SLI** : indicateur mesurable de qualité du service.
- **SLO** : objectif de qualité du service.
- **SLA** : engagement contractuel.
- **Error Budget** : quantité de défaillances acceptable.
- **Toil** : travail opérationnel manuel, répétitif et automatisable.

### DevOps

Modèle CALMS : Culture, Automation, Lean, Measurement, Sharing.

### DevSecOps

**Shift Left Security** : intégrer la sécurité le plus tôt possible dans le cycle de développement.

### Platform Engineering

**IDP (Internal Developer Platform)** : plateforme interne permettant aux développeurs d'accéder aux ressources en self-service et de réduire leur charge cognitive.

## 6. Open Standards

Les standards ouverts favorisent la portabilité, l'interopérabilité et réduisent le Vendor Lock-in.

| Standard | Signification               | Responsabilité                 |
| -------- | --------------------------- | ------------------------------ |
| OCI      | Open Container Initiative   | Standardisation des conteneurs |
| CRI      | Container Runtime Interface | Runtime                        |
| CNI      | Container Network Interface | Networking                     |
| CSI      | Container Storage Interface | Storage                        |
| SMI      | Service Mesh Interface      | Service Mesh                   |

### OCI Specifications

- **Image Specification** : format des images.
- **Runtime Specification** : exécution des conteneurs.
- **Distribution Specification** : distribution des images.

### Exemples d'implémentations

| Interface   | Technologies            |
| ----------- | ----------------------- |
| CRI         | containerd, CRI-O       |
| CNI         | Calico, Cilium, Flannel |
| CSI         | AWS EBS CSI, Ceph CSI   |
| OCI Runtime | runc                    |

### Container Runtime Architecture

    kubelet
       ↓ CRI
    containerd / CRI-O
       ↓ OCI Runtime
    runc
       ↓
    Linux Kernel (namespaces, cgroups)

Depuis Kubernetes 1.24, Dockershim a été supprimé. Docker Engine n'est pas nécessaire pour exécuter des conteneurs Kubernetes, mais les images Docker compatibles OCI restent utilisables.

# KCNA - Section 3 : Containers with Docker

## 1. Introduction to Containers

Un conteneur est un environnement d'exécution isolé contenant une application et ses dépendances, partageant le kernel du système hôte.

### Historique

| Technologie              | Objectif                                                           |
| ------------------------ | ------------------------------------------------------------------ |
| Mainframe Virtualization | Mutualisation des ressources matérielles                           |
| chroot (1979)            | Modification du répertoire racine d'un processus                   |
| Linux Namespaces         | Isolation des ressources système                                   |
| Linux cgroups            | Contrôle des ressources consommées                                 |
| LXC (2008)               | Conteneurisation Linux                                             |
| Docker (2013)            | Simplification de la création et de la distribution des conteneurs |
| Kubernetes (2014)        | Orchestration des conteneurs                                       |

### Virtual Machines vs Containers

| Virtual Machines                  | Containers                       |
| --------------------------------- | -------------------------------- |
| Virtualisation matérielle         | Virtualisation au niveau de l'OS |
| Hypervisor                        | Container Runtime                |
| Kernel propre à chaque VM         | Kernel partagé                   |
| Plus volumineuses                 | Plus légers                      |
| Démarrage généralement lent       | Démarrage rapide                 |
| Isolation généralement plus forte | Isolation des processus          |

### Linux Namespaces

Les namespaces isolent les ressources visibles par un processus.

| Namespace | Ressource isolée                 |
| --------- | -------------------------------- |
| PID       | Processus                        |
| NET       | Réseau                           |
| MNT       | Points de montage                |
| UTS       | Hostname et domain name          |
| IPC       | Inter-process communication      |
| USER      | Utilisateurs et groupes          |
| CGROUP    | Vue de la hiérarchie des cgroups |
| TIME      | Certaines horloges système       |

### Control Groups (cgroups)

Les cgroups permettent de contrôler, limiter et mesurer les ressources consommées par un ensemble de processus :

- CPU
- Memory
- Disk I/O
- Nombre de processus

**Namespaces = Isolation des ressources.**

**Cgroups = Contrôle de leur consommation.**

Un conteneur reste fondamentalement un ensemble de processus isolés exécutés sur un système d'exploitation.

## 2. Docker Desktop

### Docker Architecture

Docker repose sur une architecture client/serveur :

- **Docker CLI** : interface utilisateur permettant d'envoyer des commandes.
- **Docker Daemon (dockerd)** : gestion des images, conteneurs, réseaux et volumes.
- **Docker Registry** : stockage et distribution des images.
- **containerd** : gestion du cycle de vie des conteneurs.
- **runc** : runtime bas niveau compatible OCI.

Architecture simplifiée :

    Docker CLI
        ↓ REST API
    Docker Daemon (dockerd)
        ↓
    containerd
        ↓
    runc
        ↓
    Linux Kernel

Docker Desktop fournit un environnement intégrant Docker Engine, Docker CLI, Docker Compose et la possibilité d'activer Kubernetes.

Sur macOS et Windows, les conteneurs Linux nécessitent une couche de virtualisation Linux. Docker Desktop utilise également une VM sur Linux, contrairement à Docker Engine installé directement sur l'hôte.

Commandes de vérification :

- `docker --version` : version du client.
- `docker version` : informations sur le client et le serveur.
- `docker info` : informations sur l'environnement Docker.
- `kubectl get nodes` : vérifier les Nodes du cluster Kubernetes.

## 3. Container Images

### Image vs Container

- **Image** : template immuable contenant une application, ses dépendances et sa configuration.
- **Container** : instance d'une image disposant d'une couche accessible en écriture.

Une même image peut être utilisée pour créer plusieurs conteneurs.

### Image Layers

Une image est composée de plusieurs couches immuables (read-only layers).

    Container Writable Layer
    ------------------------
    Application Layer
    Dependencies Layer
    Base Image Layer

Docker peut partager les couches identiques entre plusieurs images et les réutiliser via son cache.

Le **Copy-on-Write (CoW)** permet à un conteneur de modifier des fichiers sans modifier les couches originales de l'image.

La couche accessible en écriture est supprimée lorsque le conteneur est supprimé.

### Image Naming

Format général :

`registry/namespace/repository:tag`

Exemple :

`docker.io/library/nginx:1.28`

- `docker.io` : registry.
- `library` : namespace.
- `nginx` : repository.
- `1.28` : tag.

### Tag vs Digest vs Image ID

| Concept  | Description                                                    |
| -------- | -------------------------------------------------------------- |
| Tag      | Référence lisible et modifiable                                |
| Digest   | Identifiant cryptographique du contenu d'un manifeste          |
| Image ID | Identifiant basé sur le contenu de la configuration de l'image |

Exemples :

- Tag : `nginx:1.28`
- Digest : `nginx@sha256:abc123...`

Le tag `latest` est utilisé par défaut lorsqu'aucun tag n'est spécifié. Il ne garantit pas que l'image correspond à la version la plus récente.

Le digest permet de référencer précisément une image ou un index d'images et d'assurer la reproductibilité des déploiements.

### Container Registries

Un registry stocke et distribue des images de conteneurs.

Exemples :

- Docker Hub
- Amazon ECR
- GitHub Container Registry (GHCR)
- Harbor
- Google Artifact Registry

Commandes principales :

| Commande               | Fonction                          |
| ---------------------- | --------------------------------- |
| `docker pull`          | Télécharger une image             |
| `docker push`          | Publier une image                 |
| `docker images`        | Lister les images locales         |
| `docker image inspect` | Inspecter une image               |
| `docker rmi`           | Supprimer une image               |
| `docker tag`           | Ajouter une référence à une image |
| `docker history`       | Afficher l'historique des couches |

### Multi-Architecture Images

Une image peut être distribuée pour plusieurs architectures matérielles :

- `linux/amd64` : processeurs x86-64.
- `linux/arm64` : processeurs ARM 64 bits.

Un **OCI Image Index** (ou Manifest List) référence plusieurs manifestes correspondant à différentes plateformes.

Docker sélectionne automatiquement l'image compatible avec la plateforme utilisée.

## 4. Running Containers

### Docker Container Lifecycle

    Created → Running → Stopped → Removed
                  ↕
                Paused

Un conteneur s'arrête lorsque son processus principal (PID 1 dans un conteneur standard) se termine.

`docker run` crée et démarre un nouveau conteneur, tandis que `docker start` redémarre un conteneur existant.

### Commandes principales

| Commande         | Fonction                                      |
| ---------------- | --------------------------------------------- |
| `docker run`     | Créer et démarrer un conteneur                |
| `docker ps`      | Lister les conteneurs actifs                  |
| `docker ps -a`   | Lister tous les conteneurs                    |
| `docker stop`    | Arrêter un conteneur                          |
| `docker start`   | Démarrer un conteneur existant                |
| `docker rm`      | Supprimer un conteneur                        |
| `docker exec`    | Exécuter une commande dans un conteneur actif |
| `docker logs`    | Consulter les logs                            |
| `docker inspect` | Inspecter sa configuration                    |
| `docker stats`   | Observer sa consommation de ressources        |

### Options de docker run

| Option     | Fonction                                               |
| ---------- | ------------------------------------------------------ |
| `-i`       | Maintenir STDIN ouvert                                 |
| `-t`       | Allouer un pseudo-terminal (TTY)                       |
| `-d`       | Detached mode (arrière-plan)                           |
| `--rm`     | Supprimer automatiquement le conteneur après son arrêt |
| `--name`   | Attribuer un nom                                       |
| `-e`       | Définir une variable d'environnement                   |
| `-p`       | Publier un port                                        |
| `-v`       | Monter un volume ou un répertoire                      |
| `--memory` | Limiter la mémoire                                     |
| `--cpus`   | Limiter les ressources CPU                             |

Exemples :

    docker run -it --rm alpine sh
    docker run -d --name web nginx
    docker exec -it web sh

## 5. Container Network Services and Volumes

### Docker Networking

| Network Driver | Description                                                      |
| -------------- | ---------------------------------------------------------------- |
| bridge         | Réseau virtuel isolé sur un même hôte                            |
| host           | Partage du réseau de l'hôte                                      |
| none           | Pas de connectivité réseau externe                               |
| overlay        | Communication entre plusieurs hôtes, notamment avec Docker Swarm |
| macvlan        | Attribution d'une adresse MAC propre au conteneur                |

Le réseau `bridge` est le réseau par défaut de Docker Engine pour les conteneurs standalone.

Les conteneurs connectés à un réseau bridge personnalisé peuvent communiquer en utilisant leurs noms grâce au DNS intégré de Docker.

### Port Mapping

Syntaxe : `-p HOST_PORT:CONTAINER_PORT`

    docker run -d -p 8080:80 nginx

Le port 8080 de l'hôte redirige vers le port 80 du conteneur.

- **EXPOSE** : documente le port utilisé par l'application.
- **-p** : publie effectivement un port sur l'hôte.
- **-P** : publie les ports exposés sur des ports hôtes attribués automatiquement.

### Container Storage

Les données stockées dans la Writable Layer d'un conteneur sont perdues lors de sa suppression.

Docker propose plusieurs mécanismes de stockage :

| Type       | Description                                  |
| ---------- | -------------------------------------------- |
| Volume     | Stockage persistant géré par Docker          |
| Bind Mount | Montage d'un fichier ou répertoire de l'hôte |
| tmpfs      | Stockage temporaire en mémoire               |

### Volume vs Bind Mount

- **Volume** : indépendant du cycle de vie du conteneur, géré par Docker.
- **Bind Mount** : dépend directement de l'arborescence du système hôte.
- **tmpfs** : non persistant, supprimé à l'arrêt du conteneur.

Exemple de volume :

    docker volume create my-data
    docker run -v my-data:/data alpine

Exemple de Bind Mount :

    docker run -d -p 8080:80 \
      -v ./html:/usr/share/nginx/html:ro nginx

L'option `:ro` monte le répertoire en lecture seule.

## 6. Building Container Images

### Dockerfile

Fichier déclaratif contenant les instructions nécessaires à la construction d'une image Docker.

| Instruction | Responsabilité                                  |
| ----------- | ----------------------------------------------- |
| FROM        | Définir l'image de base                         |
| RUN         | Exécuter une commande pendant le build          |
| COPY        | Copier des fichiers dans l'image                |
| ADD         | Copier avec des fonctionnalités supplémentaires |
| WORKDIR     | Définir le répertoire de travail                |
| ENV         | Définir une variable d'environnement            |
| ARG         | Définir une variable de build                   |
| LABEL       | Ajouter des métadonnées                         |
| EXPOSE      | Documenter un port                              |
| USER        | Définir l'utilisateur d'exécution               |
| ENTRYPOINT  | Définir la commande principale                  |
| CMD         | Définir la commande ou les arguments par défaut |

### RUN vs CMD vs ENTRYPOINT

- **RUN** : exécuté pendant la construction de l'image.
- **CMD** : commande ou arguments par défaut au démarrage du conteneur.
- **ENTRYPOINT** : programme principal exécuté au démarrage du conteneur.

Exemple :

    ENTRYPOINT ["echo"]
    CMD ["hello"]

`docker run my-image` exécute `echo hello`.

`docker run my-image world` exécute `echo world`.

Les arguments fournis à `docker run` remplacent CMD. ENTRYPOINT peut être remplacé explicitement avec `--entrypoint`.

### Shell Form vs Exec Form

- Shell Form : `CMD echo hello`
- Exec Form : `CMD ["echo", "hello"]`

L'Exec Form n'utilise pas implicitement de shell et facilite la transmission des signaux au processus principal.

### Multi-Stage Builds

Permettent de séparer l'environnement de compilation de l'environnement d'exécution.

    Build Stage
    - Compiler
    - Build dependencies
    - Source code
          ↓ COPY --from
    Runtime Stage
    - Application compilée
    - Runtime dependencies

Exemple avec Go :

    FROM golang:1.25 AS builder
    WORKDIR /app
    COPY . .
    RUN CGO_ENABLED=0 go build -o /app/server .

    FROM alpine:3.22
    COPY --from=builder /app/server /server
    ENTRYPOINT ["/server"]

Avantages :

- Images plus légères.
- Réduction de la surface d'attaque.
- Absence des outils de compilation en production.
- Séparation entre build et runtime.

### Build Cache et optimisation

Bonnes pratiques :

- Utiliser des images de base légères (Alpine, Distroless, scratch).
- Placer les instructions qui changent rarement au début du Dockerfile.
- Copier les dépendances avant le code source pour optimiser le cache.
- Utiliser `.dockerignore` pour exclure les fichiers inutiles du Build Context.
- Ne pas intégrer de secrets dans les images.
- Éviter l'exécution en root lorsque possible.

### Docker Buildx

Docker Buildx permet notamment de construire des images pour plusieurs architectures avec BuildKit.

    docker buildx build \
      --platform linux/amd64,linux/arm64 \
      -t username/my-image:1.0 \
      --push .

### Cleanup

| Commande                 | Fonction                                                  |
| ------------------------ | --------------------------------------------------------- |
| `docker image prune`     | Supprimer les images dangling                             |
| `docker container prune` | Supprimer les conteneurs arrêtés                          |
| `docker volume prune`    | Supprimer les volumes anonymes inutilisés par défaut      |
| `docker builder prune`   | Supprimer le cache de build inutilisé                     |
| `docker system prune`    | Nettoyer plusieurs types de ressources Docker inutilisées |

Attention : `docker system prune` ne supprime pas les volumes par défaut.

## 7. Points essentiels pour la KCNA

- Namespaces = isolation.
- Cgroups = contrôle des ressources.
- Les conteneurs partagent le kernel de l'hôte.
- Les images sont immuables, les conteneurs disposent d'une Writable Layer.
- Un tag est modifiable, un digest identifie un contenu précis.
- Le tag latest ne garantit pas la dernière version.
- OCI standardise les images, runtimes et leur distribution.
- EXPOSE ne publie pas un port.
- Les volumes persistent après la suppression du conteneur.
- RUN intervient au build, CMD et ENTRYPOINT au runtime.
- Les Multi-Stage Builds séparent compilation et exécution.
- Docker Buildx permet de construire des images multi-architecture.
