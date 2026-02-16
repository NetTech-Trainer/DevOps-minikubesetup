# DevOps-minikubesetup

Here is a **professional GitHub README.md file** for Minikube setup on EC2 with port forwarding.

You can copy-paste directly.

---

````markdown
# Kubernetes Minikube Setup on AWS EC2 with Port Forwarding

This guide explains how to install and run Kubernetes using Minikube on an AWS EC2 instance and expose applications externally using kubectl port-forward.

---

# 📌 Architecture

Internet Browser  
↓  
EC2 Public IP : 8080  
↓  
kubectl port-forward  
↓  
Minikube Cluster (Docker Driver)  
↓  
Kubernetes Service  
↓  
Nginx Pod  

---

# 📌 Prerequisites

- AWS EC2 Instance (Recommended: t3.medium or higher)
- OS: Amazon Linux 2 / Ubuntu
- Minimum Requirements:
  - 2 CPU
  - 4 GB RAM
  - 20 GB Storage
- Security Group Inbound Rules:

| Type | Port | Source |
|-----|------|--------|
| SSH | 22 | Your IP |
| Custom TCP | 8080 | 0.0.0.0/0 |

---

# 📌 Step 1: Connect to EC2

```bash
ssh -i your-key.pem ec2-user@your-ec2-public-ip
````

Ubuntu:

```bash
ssh -i your-key.pem ubuntu@your-ec2-public-ip
```

---

# 📌 Step 2: Update System

Amazon Linux:

```bash
sudo yum update -y
```

Ubuntu:

```bash
sudo apt update -y
```

---

# 📌 Step 3: Install Docker

Amazon Linux:

```bash
sudo yum install docker -y
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker ec2-user
newgrp docker
```

Ubuntu:

```bash
sudo apt install docker.io -y
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker ubuntu
newgrp docker
```

Verify:

```bash
docker version
```

---

# 📌 Step 4: Install kubectl

```bash
curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl
```

```bash
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
```

Verify:

```bash
kubectl version --client
```

---

# 📌 Step 5: Install Minikube

```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
```

```bash
chmod +x minikube-linux-amd64
sudo mv minikube-linux-amd64 /usr/local/bin/minikube
```

Verify:

```bash
minikube version
```

---

# 📌 Step 6: Start Minikube

```bash
minikube start --driver=docker --memory=3000 --cpus=2
```

Verify cluster:

```bash
kubectl get nodes
```

Expected output:

```bash
NAME       STATUS   ROLES           AGE   VERSION
minikube   Ready    control-plane   2m    v1.xx.x
```

---

# 📌 Step 7: Create Deployment

```bash
kubectl create deployment nginx --image=nginx
```

Verify:

```bash
kubectl get pods
```

---

# 📌 Step 8: Expose Deployment

```bash
kubectl expose deployment nginx --type=NodePort --port=80
```

Check service:

```bash
kubectl get svc
```

Example output:

```bash
NAME    TYPE       CLUSTER-IP      PORT(S)
nginx   NodePort   10.105.80.167   80:32447/TCP
```

---

# 📌 Step 9: Port Forward Service (IMPORTANT STEP)

Run:

```bash
kubectl port-forward service/nginx 8080:80 --address 0.0.0.0
```

Run in background:

```bash
nohup kubectl port-forward service/nginx 8080:80 --address 0.0.0.0 &
```

---

# 📌 Step 10: Access Application

Open browser:

```
http://your-ec2-public-ip:8080
```

Example:

```
http://54.175.201.121:8080
```

You should see:

```
Welcome to nginx!
```

---

# 📌 Verification Commands

Check nodes:

```bash
kubectl get nodes
```

Check pods:

```bash
kubectl get pods
```

Check services:

```bash
kubectl get svc
```

Check minikube status:

```bash
minikube status
```

---

# 📌 Useful Commands

Stop minikube:

```bash
minikube stop
```

Start minikube:

```bash
minikube start --driver=docker
```

Delete cluster:

```bash
minikube delete
```

---

# 📌 Troubleshooting

Check logs:

```bash
kubectl describe pod <pod-name>
```

Check service:

```bash
kubectl get svc
```

Test internally:

```bash
curl http://192.168.49.2:<nodeport>
```

---

# 📌 Why Port Forwarding is Required on EC2

Minikube runs inside Docker network which is not directly accessible from EC2 public IP.

Port forwarding exposes Kubernetes services externally.

---

# 📌 Conclusion

You have successfully:

* Installed Docker
* Installed kubectl
* Installed Minikube
* Created Kubernetes cluster
* Deployed Nginx application
* Exposed application externally using port forwarding

---
