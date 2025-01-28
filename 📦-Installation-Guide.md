
#### **Introduction**  
Getting **ingress-nginx-Public** up and running on your Kubernetes cluster is a breeze! 🌟 In this guide, we'll walk you through the installation process, ensuring you're ready to deploy NGINX as your ingress gateway for public services. 🚀 Whether you prefer Helm or kubectl, we've got you covered with both methods. Let’s dive in! 🔧

---

#### **Pre-Requisites**  
Before you begin, make sure you have the following set up:
- A running **Kubernetes** cluster (either local or cloud-based).
- `kubectl` installed and configured to interact with your cluster.  
- [[Helm](https://helm.sh/docs/intro/install/)](https://helm.sh/docs/intro/install/) (optional, for Helm users).

---

#### **Step 1: Install with Helm**  
Helm makes installing **ingress-nginx-Public** incredibly easy. If you're using Helm, follow these steps:  

1. Add the Helm chart repository:
   ```bash
   helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
   helm repo update
   ```

2. Install the **ingress-nginx-Public** chart:
   ```bash
   helm install ingress-nginx ingress-nginx/ingress-nginx
   ```

3. Verify the installation:
   ```bash
   kubectl get pods -n ingress-nginx
   ```

---

#### **Step 2: Install with kubectl**  
If you prefer using `kubectl` instead of Helm, here’s how you can install **ingress-nginx-Public** manually:

1. Apply the Kubernetes manifest:
   ```bash
   kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/cloud/deploy.yaml
   ```

2. Verify the installation:
   ```bash
   kubectl get pods -n ingress-nginx
   ```

---

#### **Step 3: Accessing the Ingress Controller**  
Once installed, you can access the **ingress-nginx-Public** controller via the assigned external IP or load balancer. Run this to find the IP:

```bash
kubectl get svc -n ingress-nginx
```

---

