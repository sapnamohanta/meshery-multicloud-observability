# Tutorial: Multi-Cloud Kubernetes Deployment with Service Mesh Observability

**Author:** Sapna Mohanta
**Target audience:** DevOps learners and cloud-native practitioners

## Overview
This tutorial walks you through deploying a sample application across two Kubernetes clusters (one on AWS EKS and one on GCP GKE), installing a service mesh, and using Meshery to observe and manage the mesh. Use Meshery Playground when possible for a live environment without extra setup.

## Prerequisites
- Basic knowledge of Kubernetes and kubectl
- Meshery account or access to Meshery Playground
- AWS and GCP accounts for clusters, or use Playground clusters
- kubectl configured for your clusters

## Quick steps
1. Prepare clusters (EKS and GKE) or choose Playground clusters.
2. Deploy a simple microservice app to both clusters.
3. Install a service mesh (Istio or Linkerd).
4. Connect clusters to Meshery and import the provided design.
5. Run Meshery experiments and follow interactive steps.
6. Observe topology and metrics via Meshery dashboards.

## Commands example
```bash
kubectl --context=eks-context apply -f k8s/sample-app.yaml
kubectl --context=gke-context apply -f k8s/sample-app.yaml
```

## Troubleshooting
- Check `kubectl get pods -A` for pod status.
- Verify mesh control plane pods are running before injecting sidecars.
- Ensure Meshery agent shows connected clusters in Meshery UI.
