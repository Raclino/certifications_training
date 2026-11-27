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

| Type | Description |
|---|---|
| Horizontal (Out/In) | Ajouter ou supprimer des instances |
| Vertical (Up/Down) | Modifier les ressources d'une instance |

### Stratégies de scaling

| Stratégie | Description |
|---|---|
| Reactive | Réagir aux métriques actuelles |
| Scheduled | Suivre un calendrier prédéfini |
| Predictive | Anticiper la charge future |

### Kubernetes Autoscaling

| Outil | Responsabilité |
|---|---|
| HPA (Horizontal Pod Autoscaler) | Nombre de Pods |
| VPA (Vertical Pod Autoscaler) | Ressources CPU/RAM des Pods |
| Cluster Autoscaler | Nombre de Nodes |
| KEDA | Scaling basé sur des événements externes |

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

| Niveau | Description |
|---|---|
| Sandbox | Projet émergent |
| Incubating | Adoption et maturité croissantes |
| Graduated | Projet mature, largement adopté |
| Archived | Projet archivé |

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

| Rôle | Responsabilité |
|---|---|
| Software Engineer | Développement applicatif |
| DevOps | Collaboration Dev/Ops et automatisation |
| SRE | Fiabilité des systèmes |
| CloudOps | Exploitation des infrastructures cloud |
| DevSecOps | Intégration de la sécurité au SDLC |
| Platform Engineer | Plateformes internes et self-service |
| Cloud Architect | Conception des architectures cloud |
| Data Engineer | Pipelines et infrastructures de données |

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

| Standard | Signification | Responsabilité |
|---|---|---|
| OCI | Open Container Initiative | Standardisation des conteneurs |
| CRI | Container Runtime Interface | Runtime |
| CNI | Container Network Interface | Networking |
| CSI | Container Storage Interface | Storage |
| SMI | Service Mesh Interface | Service Mesh |

### OCI Specifications

- **Image Specification** : format des images.
- **Runtime Specification** : exécution des conteneurs.
- **Distribution Specification** : distribution des images.

### Exemples d'implémentations

| Interface | Technologies |
|---|---|
| CRI | containerd, CRI-O |
| CNI | Calico, Cilium, Flannel |
| CSI | AWS EBS CSI, Ceph CSI |
| OCI Runtime | runc |

### Container Runtime Architecture

    kubelet
       ↓ CRI
    containerd / CRI-O
       ↓ OCI Runtime
    runc
       ↓
    Linux Kernel (namespaces, cgroups)

Depuis Kubernetes 1.24, Dockershim a été supprimé. Docker Engine n'est pas nécessaire pour exécuter des conteneurs Kubernetes, mais les images Docker compatibles OCI restent utilisables.
