# TroubleShooting K8s Cluster

This document provides a practical step-by-step guide to troubleshoot common Kubernetes cluster issues, especially when the cluster or control plane components are not functioning as expected.

---

## Kube API Server

The Kubernetes API Server is the core component of the control plane. If the API server is down or unreachable, kubectl commands will fail and the cluster will appear unhealthy.

### Symptoms
- kubectl commands fail or hang
- API server pods not running
- Cluster becomes unreachable

![alt text](./images/image.png)

### Checks
```bash
kubectl cluster-info
kubectl get componentstatuses
```

If the API server is running as a static pod:
```bash
ls /etc/kubernetes/manifests/
```

Check API server related logs:
```bash
sudo journalctl -u kubelet
```

---

## Check Node Status

![alt text](./images/image-2.png)

Node status indicates whether kubelet is running properly and communicating with the control plane.
![alt text](./images/image-1.png)

### Command
```bash
kubectl get nodes
```
![alt text](./images/image-6.png)


### Possible States
- Ready – Node is healthy
- NotReady – kubelet or container runtime issue
- Unknown – Node not reachable

### Detailed Node Info
```bash
kubectl describe node <node-name>
```
![alt text](./images/image-5.png)

![alt text](./images/image-4.png)

---

## Check K8s Service

Ensure Kubernetes services such as kubelet and the container runtime are running.

### Check kubelet
```bash
sudo systemctl status kubelet
```
![alt text](./images/image-3.png)

### Restart kubelet
```bash
sudo systemctl restart kubelet
```

### Check container runtime

Docker:
```bash
sudo systemctl status docker
```

Containerd:
```bash
sudo systemctl status containerd
```

---

## Checking System Pods

System pods run in the kube-system namespace and are essential for cluster operations.

### List system pods
```bash
kubectl get pods -n kube-system
```

### Describe pod
```bash
kubectl describe pod <pod-name> -n kube-system
```

### View logs
```bash
kubectl logs <pod-name> -n kube-system
```

---

---

## Possible Fixes

### Ensure Docker and Kubelet Services Are Running

Both Docker (or container runtime) and kubelet must be active.

```bash
sudo systemctl start docker
sudo systemctl start kubelet
sudo systemctl enable docker
sudo systemctl enable kubelet
```

---
---

### Verify kubelet Logs

```bash
sudo journalctl -u kubelet -f
```

---

---

### Validate Network Configuration

Ensure CNI plugin is installed and functioning.

```bash
kubectl get pods -n kube-system | grep -E "calico|flannel|weave"
```

---


---

### Check Disk and Memory Availability

```bash
df -h
free -m
```

---


---


### Check Pod Scheduling Issues

```bash
kubectl describe pod <pod-name>
```

Check for insufficient resources, taints, or volume issues.

---


---

### Validate Cluster Networking

```bash
kubectl run test --./images/image=busybox -it --restart=Never -- nslookup kubernetes.default
```

---

![alt text](./images/image-8.png)

---

### Restart Control Plane Components

For kubeadm-based clusters:
```bash
sudo systemctl restart kubelet
```

---

![alt text](./images/image-7.png)

---

## Summary

This guide covers:
- API server troubleshooting
- Node health validation
- kubelet and container runtime checks
- System pod analysis
- Logs, networking, and certificate validation

Following these steps methodically helps resolve most Kubernetes cluster issues.
