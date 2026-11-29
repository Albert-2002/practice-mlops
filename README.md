# practice-mlops

## Docker

### Build the image

From the project directory, run:

```bash
docker build -t practice-mlops .
```

### Run the container

```bash
docker run -d --name practice-mlops -p 8080:8080 practice-mlops
```

The application is available at `http://localhost:8080`.

### Stop the container

```bash
docker stop practice-mlops
```

### Remove the container

```bash
docker rm practice-mlops
```

### Remove the image

```bash
docker rmi practice-mlops
```

## Kubernetes

### Step 1: Create a cluster

Create a local kind cluster named `learn` using Kubernetes node image `v1.34.0`:

```bash
kind create cluster --name learn --image kindest/node:v1.34.0
```

### Step 2: Turn a pod on and off

The `pod.yaml` file defines a single nginx pod.

Create a file named `pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - containerPort: 80
```

Turn the pod on:

```bash
kubectl apply -f pod.yaml
```

Turn the pod off:

```bash
kubectl delete -f pod.yaml
```

`kubectl apply` is safe to run more than once. A deleted bare pod is not recreated automatically.

Quick alternative without a file:

```bash
kubectl run nginx-pod --image=nginx
kubectl delete pod nginx-pod
```

### Step 3: Turn the Flask app on and off

The `deployment.yaml` file runs three Flask replicas.

Turn the app on:

```bash
kubectl apply -f deployment.yaml
```

Pause the app without deleting the Deployment:

```bash
kubectl scale deployment flask-demo --replicas=0
```

Resume the app:

```bash
kubectl scale deployment flask-demo --replicas=3
```

Remove the app completely:

```bash
kubectl delete -f deployment.yaml
```

Access the app from your machine:

```bash
kubectl port-forward deployment/flask-demo 8080:8080
curl http://localhost:8080/greet
```

Stop the port-forward with `Ctrl+C`.

### Useful kubectl commands

Check the active cluster:

```bash
kubectl config current-context
kubectl cluster-info
```

List resources:

```bash
kubectl get pods
kubectl get pods -o wide
kubectl get deployments
kubectl get services
kubectl get all
```

Inspect resources:

```bash
kubectl describe pod nginx-pod
kubectl describe deployment flask-demo
kubectl get events --sort-by=.lastTimestamp
```

View logs:

```bash
kubectl logs nginx-pod
kubectl logs -f deployment/flask-demo
```

Open a shell inside a pod:

```bash
kubectl exec -it nginx-pod -- sh
```

Check rollout status after applying a Deployment:

```bash
kubectl rollout status deployment/flask-demo
```

### Cleanup

Delete the whole kind cluster:

```bash
kind delete cluster --name learn
```
