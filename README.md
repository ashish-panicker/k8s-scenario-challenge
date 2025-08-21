# **Scenario Challenge: Scalable Online Shop in Kubernetes**

## Topics covered

* Deployments & Services (ClusterIP, NodePort, LoadBalancer, ExternalName)
* Labels & selectors
* Manual scaling (`kubectl scale`)
* Horizontal Pod Autoscaler (HPA) with Metrics Server
* Exposing apps over HTTP
* Ingress basics (you asked to update ingress)
* Watching services & endpoints
* Using YAML vs imperative commands
* Generating load to test scaling
* API server communication concepts

Imagine you’ve been asked to deploy a **mini online shop application** in your Kubernetes cluster.
The application has:

1. **Frontend** (nginx serving static shop UI)
2. **Backend API** (simple Spring Boot API or another HTTP service you choose)
3. **Database** (MySQL running inside K8s for demo purposes)

The shop must be:

* Accessible **externally** via Ingress (on port 80).
* Scalable both **manually** and **automatically** using HPA.
* Monitored using `kubectl top` to verify load & scaling.

---

## **Tasks for You**

### **Step 1: Deploy Backend API**

* Create a **Deployment** with 2 replicas for a simple backend API (use `nginx` if you don’t want to build your own API).
* Expose it via a **ClusterIP service**.
* Apply labels like `app: shop-backend`.

Challenge: Make sure the service only points to backend Pods.

---

### **Step 2: Deploy Frontend**

* Create a **Deployment** for frontend (`nginx`) with 2 replicas.
* Configure it to call the backend service (`shop-backend`) inside the cluster.
* Expose frontend via a **NodePort service** temporarily.

Challenge: Can you curl the frontend from inside another pod and see it respond correctly?

---

### **Step 3: Add Ingress**

* Replace NodePort with an **Ingress resource** so the shop is accessible at `http://shop.local/`.
* Frontend should be exposed on `/`, backend on `/api`.

Challenge: Make ingress route traffic correctly (you’ll need labels + service ports right).

---

### **Step 4: Add Database**

* Deploy a **MySQL Pod** using `Deployment` or `StatefulSet`.
* Expose it with a **ClusterIP service** (only backend should talk to it).
* Add ConfigMap/Secret for credentials.

Challenge: Backend should be configured to read DB credentials from environment variables.

---

### **Step 5: Scaling**

* **Manual scaling**: Use `kubectl scale` to increase frontend replicas to 5. Verify load balancing works by checking different Pod IPs get hit.
* **Automatic scaling**:

  * Install & configure **Metrics Server**.
  * Apply HPA to **backend** (`min=2`, `max=10`, target CPU=50%).
  * Generate load using a busybox pod (`while true; do wget -q -O- http://shop.local/api; done`).

Challenge: Watch the backend scale up automatically when load increases.

---

### **Step 6: Monitoring & Debugging**

* Use `kubectl get endpoints` to see which Pods are behind each Service.
* Use `kubectl top pods` and `kubectl top nodes` to see resource usage.
* Test scaling by reducing load and watching Pods scale down.

---

# **Your Mission**

By the end, you should have:

* **Frontend + Backend + Database** running inside Kubernetes.
* Exposed via **Ingress**.
* Backend scaling **manually** and **automatically** with HPA.
* Ability to **observe scaling** in real time using `kubectl top` and `kubectl get hpa`.

---

This scenario will force you to use **Deployments, Services, Labels, Ingress, Manual vs Automatic Scaling, Metrics Server, Load generation, and Debugging**
