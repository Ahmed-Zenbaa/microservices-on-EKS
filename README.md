# 🚀 Microservices Deployment with Docker, Terraform, Kubernetes & GitLab CI/CD

**Author:** [Ahmed Zenbaa](https://github.com/Ahmed-Zenbaa)


---
---

## *🧩 Overview*

*This project demonstrates a complete end-to-end DevOps workflow for deploying a Python microservice.*

*It includes implementation of containerization, infrastructure provisioning, Kubernetes deployment, CI/CD automation, and application monitoring.*

### *Key Objectives*

1.  *🐳 Dockerize a Python-based microservice*
2.  *🌐 Provision an EKS Kubernetes cluster using Terraform*
3.  *☸️ Deploy the microservice on Kubernetes*
4.  *🔓 Expose the service to the internet via LoadBalancer*
5.  *⚙️ Implement automated CI/CD using GitLab*
6.  *📊 Configure monitoring and health checks*

---
---

## *🐳 Step 1 — Dockerize the Application*

## *Creating the Dockerfile:*

*The application is containerized using a lightweight* python:3.11-alpine *base image.*

### *Some Modifications were made to the files to build a working image:*

- **.dockerignore** excludes **Deploy/** and **Terraform/** folders and the **.gitlab-ci.yml** to keep the image clean.
- Fixed dependency issues by adding **werkzeug** and pinning **Flask==2.2.2**
- Modified **run.py** to bind the app to 0.0.0.0 instead of localhost for accessibility.

### *Building and Pushing the image:*

```bash
docker build -t ahmedzenbaa/python-app:1.0.0 .
docker push ahmedzenbaa/python-app:1.0.0
```

---
---

## *🏗️ Step 2 — Provision a Kubernetes Cluster with Terraform*

*Terraform automates provisioning of the EKS (Elastic Kubernetes Service) cluster on AWS.*

### *Terraform Directory Structure:*

*Terraform/*

├── main.tf

├── variables.tf

├── terraform.tf

└── outputs.tf

### *📄File Descriptions:*

- variables.tf *— Defines region and cluster configuration variables.*
- main.tf *— Creates the VPC, subnets, and EKS cluster modules.*
- terraform.tf *— Specifies the provider configuration.*
- outputs.tf *— Exports the cluster endpoint and name for later use.*

> **Note**  
> I had my AWS CLI configured with my AWS account credentials.  
> (You should do the same.)

---
### *Terraform Commands:*

```bash
cd Terraform/

terraform init
terraform plan
terraform apply
```
![Terraform Apply Output](screenshots/terraform_apply.png)

*Once complete, configure kubectl to connect to your new cluster:*

```bash
aws eks update-kubeconfig \
  --region $(terraform output -raw region) \
  --name $(terraform output -raw cluster_name)
```


*Verify:*

```bash
kubectl get nodes
```

---
---

## *☸️ Step 3 — Deploy the Microservice on Kubernetes*

### *Deployment Directory Structure:*

*Deploy/*

├── python-app.yaml

├── nginx-conf-cm.yaml

├── nginx.yaml

└── kube-prometheus-stack-values.yaml

### *📄File Descriptions:*

---

#### `python-app.yaml`

**Defines:**
- A Deployment for the Python app.  
- A ClusterIP Service for internal communication.  
- Includes readiness and liveness probes on the `/users` endpoint.

---

#### `nginx-conf-cm.yaml`

*A ConfigMap defining the NGINX reverse proxy configuration that forwards traffic to the Python service.*

---

#### `nginx.yaml`

**Creates:**
- An NGINX Deployment.  
- A LoadBalancer Service to expose the application externally.

---

### *Apply Kubernetes Resources:*

- Apply the Python app YAML file:

```bash
kubectl apply -f Deploy/python-app.yaml
```

- Apply the nginx conf and nginx YAML files:
    
```bash 
    kubectl apply -f Deploy/nginx-conf-cm.yaml
    
    kubectl apply -f Deploy/nginx.yaml
```
    
- *After deployment, AWS provisions a LoadBalancer with a public DNS name:*

![K8s Resources Output](screenshots/deployed_k8s_1.png)

*you can get it with this command*

```bash
kubectl get service nginx-service -o jsonpath='http://{.status.loadBalancer.ingress[0].hostname}'
```

- Now we can access the DNS name for this LoadBalancer to connect to our application, which is accessible from the internet:
![Web Application Output](screenshots/browser_output_1.png)

---
---

## *⚙️ Step 4 — CI/CD Pipeline with GitLab CI*

*A GitLab CI/CD pipeline automates image builds and deployments to Kubernetes.*

### *Pipeline Overview:*

*Build Stage:*

- Builds Docker image.

- Pushes image to DockerHub.

*Deploy Stage:*

- Updates the image in the Kubernetes Deployment.

- Shows the new image tag

- Verifies rollout success.

*Required Variable:*

EKS_CLUSTER_KUBECONFIG *–* contains kubeconfig credentials for the EKS cluster.

---
*✅ Result:*

*Every push triggers a pipeline that automatically rebuilds, publishes, and redeploys the application.*

- I updated the code to trigger the pipeline by editing the first user with id (1) to my name (Ahmed Zenbaa)
- The pipeline runs
![Pipeline Output](screenshots/pipeline.png)
- And Deploys new Docker Image
![DockerHub Output](screenshots/docker_hub.png)
- with the new image tag
![New Image Tag Output](screenshots/image_tag.png)
- The new output of user 1 data
![New Web Application Output](screenshots/browser_output_2.png)

---
---

## *📊 Step 5 — Monitoring & Health Checks*

### *These provide visibility into cluster health, app uptime, and performance metrics:*

- Liveness and readiness probes on the Python app pod with the /users endpoint.
![Health Check Output](screenshots/health_check.png)
- Deployed kube-prometheus-stack
    - Prometheus
    - Grafana
    - Alertmanager

With these steps:
- Adding the helm repo and updating it
```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```
- Installing the stack with our custom values.yaml file
```bash
helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack  -f Deploy/kube-prometheus-stack-values.yaml --namespace monitoring --create-namespace
```
---
- Prometheus: shows the cluster and application metrics

![Prometheus Output](screenshots/prometheus.png)

- Grafana: Contains dashboards that visualize the metrics needed to monitor the cluster and the application

![Grafana Node Output](screenshots/grafana_node.png)
![Grafana Pod Output](screenshots/grafana_pod.png)

- Alertmanager: shows issues with the cluster and the application:

For Example, I edited the image of the Python app to a non-existent tag to cause a failed pod and got these alerts

![Alertmanager Output](screenshots/alert_manager.png)

---
---
## 🙌 Thank You
Thanks for taking the time to explore this project!

If you found it helpful, feel free to ⭐ the repo or contribute.
