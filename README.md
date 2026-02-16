# GKE-Autopilot-Cluster-Deployment
Deploying and managing a Google Kubernetes Engine (GKE) Autopilot cluster, deploying workloads, and inspecting Kubernetes resources using the Google Cloud Console.

# Deploying GKE Autopilot Clusters and Workloads

This project demonstrates how to deploy a **Google Kubernetes Engine (GKE) Autopilot cluster**, run a sample workload, and inspect Kubernetes resources using the **Google Cloud Console**.

The lab focuses on understanding GKE cluster creation, workload deployment, and observability of Kubernetes objects such as Deployments and Pods.

---

## 🛠 Technologies Used

- Google Kubernetes Engine (GKE)
- GKE Autopilot mode
- Kubernetes
- Google Cloud Console
- NGINX container image

---

## 📐 Key Concepts Covered

- GKE Autopilot cluster deployment
- Regional vs zonal clusters
- Kubernetes Deployments and Pods
- Workload observability in GKE
- Kubernetes YAML configuration inspection

---

## 🚀 Implementation Overview

### 1️⃣ Deploying a GKE Autopilot Cluster

- Created a **regional GKE Autopilot cluster** using the Google Cloud Console
- Configured the cluster in the `us-west1` region
- Used default Autopilot settings to leverage Google‑managed infrastructure
- Observed cluster details including storage configuration and system components

**Cluster Name:** `autopilot-cluster-1`  
**Mode:** Autopilot  
**Region:** `us-west1`

Autopilot mode abstracts node management and applies Google’s production‑ready best practices automatically.

---

### 2️⃣ Deploying a Sample Workload

- Deployed an **NGINX Deployment** using the Google Cloud Console
- Used the `nginx:latest` container image
- Created a Deployment with **three Pod replicas**
- Verified successful rollout and Pod creation

**Deployment Name:** `nginx-1`

This demonstrates Kubernetes declarative workload management and automatic Pod scheduling.

---

### 3️⃣ Inspecting Workloads and Pods

Using the Google Cloud Console, the following workload details were examined:

- **Overview tab**
  - Resource utilization metrics
  - Managed Pods
  - Links to logs and monitoring

- **Details tab**
  - Pod specifications
  - Replica status
  - Horizontal Pod Autoscaler configuration

- **Revision History**
  - Deployment version tracking

- **Events**
  - Kubernetes lifecycle events

- **YAML**
  - Full Kubernetes manifest for the Deployment and Pods

Additionally, individual Pod details were inspected, including:
- Node assignment
- Resource usage
- Events and logs
- Pod‑level YAML configuration

---

## 🧠 Key Learnings

- How GKE Autopilot simplifies Kubernetes cluster management
- How Kubernetes Deployments manage Pod replicas
- How to inspect and troubleshoot workloads using the GKE console
- Understanding the relationship between Deployments, Pods, and nodes
- Reading and interpreting Kubernetes YAML manifests

---

## 📎 Notes

This project was completed as part of the **Google Cloud Skills Boost** learning path focused on **Kubernetes architecture and GKE Autopilot clusters**.

