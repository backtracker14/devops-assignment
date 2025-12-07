# Kubernetes



## 1. What is Kubernetes?

Kubernetes: an open-source platform for automating the deployment, scaling, and management of containers. It’s basically like a maestro if Docker containers are each a single musician playing in an orchestra.

## 2. Explain the purpose of master and worker nodes, and how to identify whether a node is master or worker:

1. Master Node: Controls the cluster, handles scheduling, stores the state of the cluster and sends instructions to the worker nodes. Runs components like the API Server and Scheduler.

2. Worker Node: Executes the work directed by the Master Node.

3. How to identify: using the command “kubectl get nodes”.


## 3. Try installing K8s, K3s, or MicroK8s and perform a sample deployment.

I used the Kubernetes cluster built-in Docker Desktop.
```bash
>kubernetes get nodes
NAME             STATUS   ROLES           AGE   VERSION
docker-desktop   Ready    control-plane   3m    v1.34.1
```

Sample Deployment:

```bash
kubectl create deployment my-nginx --image=nginx
kubectl expose deployment my-nginx --type=LoadBalancer --port=80
```


