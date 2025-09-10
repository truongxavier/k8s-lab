# 🚀 k8s-lab

Laboratoire Kubernetes basé sur **K3s** et déployé sur un cluster multi-nœuds (1 master + 2 workers).  
Ce projet sert de support de formation DevOps et d’expérimentation pour apprendre les bonnes pratiques :  
**Git → Bastion → Cluster K3s → Déploiement GitOps**.

---

## 📑 Objectifs du projet

- Apprendre à gérer un cluster Kubernetes **comme un vrai DevOps**.
- Versionner la configuration dans **GitHub** (source of truth).
- Déployer les workloads avec `kubectl` et **Kustomize**.
- Préparer le terrain à une vraie stratégie **GitOps** (ArgoCD / FluxCD).

---

## 🏗️ Architecture

- **VM Bastion** : poste d’administration, accès `kubectl`, pull du repo GitHub.
- **VM C1** : master (control-plane).
- **VM C2 / C3** : workers.
- **Traefik** : Ingress Controller (installé par défaut avec K3s).

---

## 📦 Contenu actuel

### Application de test : `echoserver`

- **Deployment** (`deployment.yaml`) : déploie un pod `ealen/echo-server`.
- **Service** (`service.yaml`) : expose l’application en interne au cluster.
- **Ingress** (`ingress.yaml`) : publie l’URL `/echo` via Traefik.
- **Kustomization** (`kustomization.yaml`) : regroupe les manifests.

---

## 🔧 Déploiement manuel

### 1. Depuis le bastion
```bash
git clone git@github.com:truongxavier/k8s-lab.git
cd k8s-lab
