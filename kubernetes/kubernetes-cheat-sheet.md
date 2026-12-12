# Kubernetes Cheat Sheet

Covers everything you'll realistically use, grouped by task. Anything else: `kubectl COMMAND --help` or `kubectl explain RESOURCE`. Everything works with `oc` on OpenShift too.

## Setup and shortcuts

```bash
alias k=kubectl
source <(kubectl completion bash)
complete -o default -F __start_kubectl k

kubectl version --client
kubectl cluster-info
kubectl api-resources              # every resource type, with short names
kubectl api-versions
```

**Short names:** `po` pods, `deploy` deployments, `svc` services, `ns` namespaces, `cm` configmaps, `pvc` persistentvolumeclaims, `pv` persistentvolumes, `ing` ingresses, `sa` serviceaccounts, `rs` replicasets, `ds` daemonsets, `sts` statefulsets, `no` nodes, `ep` endpoints, `hpa` horizontalpodautoscalers.

## Contexts and namespaces

```bash
kubectl config get-contexts
kubectl config current-context
kubectl config use-context kind-learn
kubectl config set-context --current --namespace=NS    # change default namespace
kubectl config view                                     # kubeconfig (secrets hidden)
kubectl config delete-context NAME

kubectl get ns
kubectl create ns NAME
kubectl delete ns NAME                  # deletes EVERYTHING inside it
kubectl get pods -n NS                  # one namespace
kubectl get pods -A                     # all namespaces
```

## Viewing resources

```bash
kubectl get pods
kubectl get pods -o wide                # node and IP
kubectl get pods -o yaml                # full YAML
kubectl get pods -o json
kubectl get pods -o name                # just names
kubectl get pod NAME -o jsonpath='{.status.podIP}'
kubectl get pods --show-labels
kubectl get pods -l app=web             # filter by label
kubectl get pods -l 'app in (web,api)'
kubectl get pods --field-selector status.phase=Running
kubectl get pods -w                     # watch live
kubectl get pods --sort-by=.metadata.creationTimestamp
kubectl get all                         # main workload types
kubectl get pods,svc,deploy             # several types at once
kubectl get events --sort-by=.lastTimestamp
kubectl get nodes -o wide
kubectl top pods                        # CPU/memory (needs metrics-server)
kubectl top nodes
```

## Inspect and debug

```bash
kubectl describe pod NAME               # details + Events (start here)
kubectl describe node NAME
kubectl describe svc NAME
kubectl logs NAME
kubectl logs -f NAME                    # follow
kubectl logs NAME -c CONTAINER          # multi-container pod
kubectl logs NAME --previous            # last crashed instance
kubectl logs NAME --tail=50 --since=10m
kubectl logs -l app=web --all-containers   # logs by label
kubectl logs deploy/NAME                # logs from a deployment's pod
kubectl exec -it NAME -- sh             # shell in a pod
kubectl exec NAME -- env                # run one command
kubectl exec -it NAME -c CONTAINER -- sh
kubectl port-forward pod/NAME 8080:80
kubectl port-forward svc/NAME 8080:80
kubectl cp NAME:/path/file ./file       # copy out (and the reverse)
kubectl debug -it NAME --image=busybox --target=CONTAINER   # ephemeral debug container
kubectl run tmp --rm -it --image=curlimages/curl --restart=Never -- curl -s http://SERVICE
kubectl explain pod.spec.containers     # built-in field docs
kubectl explain deployment --recursive
```

## Creating and changing resources

```bash
kubectl apply -f file.yaml              # create or update (the standard way)
kubectl apply -f folder/                # every YAML in a folder
kubectl apply -f https://url/file.yaml
kubectl apply -k overlay/               # Kustomize
kubectl diff -f file.yaml               # preview changes
kubectl create -f file.yaml             # create only (fails if it exists)
kubectl replace -f file.yaml
kubectl delete -f file.yaml
kubectl edit deploy NAME                # edit live in $EDITOR
kubectl patch deploy NAME -p '{"spec":{"replicas":3}}'
kubectl label pod NAME env=dev
kubectl label pod NAME env-             # remove a label
kubectl annotate pod NAME note="text"
kubectl delete pod NAME
kubectl delete pod NAME --grace-period=0 --force   # stuck pods
kubectl delete pods -l app=web
kubectl delete all -l app=web
```

### Generate YAML instead of writing it by hand

```bash
kubectl create deployment web --image=nginx --replicas=3 --dry-run=client -o yaml > deploy.yaml
kubectl expose deployment web --port=80 --target-port=8080 --dry-run=client -o yaml
kubectl run mypod --image=nginx --dry-run=client -o yaml
```

`--dry-run=client -o yaml` is the fastest way to get a starting file.

## Deployments and rollouts

```bash
kubectl create deployment web --image=nginx:1.27
kubectl scale deploy web --replicas=5
kubectl autoscale deploy web --min=2 --max=10 --cpu-percent=80
kubectl set image deploy/web nginx=nginx:1.28
kubectl set env deploy/web KEY=value
kubectl set resources deploy/web --limits=cpu=500m,memory=256Mi
kubectl rollout status deploy/web
kubectl rollout history deploy/web
kubectl rollout history deploy/web --revision=2
kubectl rollout undo deploy/web
kubectl rollout undo deploy/web --to-revision=2
kubectl rollout restart deploy/web      # re-create pods (e.g., after a ConfigMap change)
kubectl rollout pause deploy/web
kubectl rollout resume deploy/web
```

## Services and networking

```bash
kubectl expose deploy web --port=80 --target-port=8080
kubectl expose deploy web --type=NodePort --port=80
kubectl get svc
kubectl get endpoints web               # empty = selector doesn't match labels
kubectl get ingress
kubectl get networkpolicy
```

**Service types:** `ClusterIP` (internal only, default), `NodePort` (a port on every node), `LoadBalancer` (cloud load balancer), `ExternalName` (DNS alias).

### Cluster DNS names

```bash
service                                  # same namespace
service.namespace                        # across namespaces
service.namespace.svc.cluster.local      # fully qualified
```

## ConfigMaps and Secrets

```bash
kubectl create configmap cfg --from-literal=KEY=value
kubectl create configmap cfg --from-file=config.json
kubectl create configmap cfg --from-env-file=.env
kubectl get cm cfg -o yaml

kubectl create secret generic sec --from-literal=API_KEY=abc123
kubectl create secret generic sec --from-file=./key.txt
kubectl create secret docker-registry regcred \
  --docker-server=REGISTRY --docker-username=USER --docker-password=PASS
kubectl create secret tls my-tls --cert=tls.crt --key=tls.key
kubectl get secret sec -o jsonpath='{.data.API_KEY}' | base64 -d
```

Base64 is encoding, not encryption. Never commit real secrets to Git.

## Storage

```bash
kubectl get pv
kubectl get pvc
kubectl get storageclass
kubectl describe pvc NAME               # Pending? read the Events
kubectl delete pvc NAME
```

## Nodes and scheduling

```bash
kubectl get nodes
kubectl cordon NODE                     # stop scheduling new pods there
kubectl uncordon NODE
kubectl drain NODE --ignore-daemonsets --delete-emptydir-data   # evict pods for maintenance
kubectl taint nodes NODE key=value:NoSchedule
kubectl taint nodes NODE key=value:NoSchedule-    # remove
kubectl label node NODE disk=ssd
```

## Access control (RBAC)

```bash
kubectl auth whoami
kubectl auth can-i create pods
kubectl auth can-i delete deploy --as=USER -n NS
kubectl get sa
kubectl create sa NAME
kubectl create role pod-reader --verb=get,list --resource=pods
kubectl create rolebinding rb --role=pod-reader --user=USER
kubectl get roles,rolebindings,clusterroles,clusterrolebindings
```

## Jobs and CronJobs

```bash
kubectl create job once --image=busybox -- echo hello
kubectl create cronjob nightly --image=busybox --schedule="0 2 * * *" -- echo hi
kubectl get jobs,cronjobs
kubectl create job manual --from=cronjob/nightly
```

## Manifest skeletons

### Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: app
  labels: { app: app }
spec:
  containers:
    - name: app
      image: myimage:1.0
      ports: [{ containerPort: 8080 }]
```

### Deployment (with the pieces that matter)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app
spec:
  replicas: 3
  selector:
    matchLabels: { app: app } # must match template labels
  template:
    metadata:
      labels: { app: app }
    spec:
      containers:
        - name: app
          image: myimage:1.0
          ports: [{ containerPort: 8080 }]
          envFrom:
            - configMapRef: { name: app-config }
          env:
            - name: API_KEY
              valueFrom:
                secretKeyRef: { name: app-secrets, key: API_KEY }
          resources:
            requests: { cpu: 100m, memory: 128Mi }
            limits: { cpu: 500m, memory: 256Mi }
          readinessProbe:
            httpGet: { path: /, port: 8080 }
            initialDelaySeconds: 3
            periodSeconds: 5
          livenessProbe:
            httpGet: { path: /, port: 8080 }
            initialDelaySeconds: 10
            periodSeconds: 10
```

### Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: app
spec:
  type: ClusterIP
  selector: { app: app }
  ports:
    - port: 80
      targetPort: 8080
```

### PersistentVolumeClaim

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests: { storage: 1Gi }
```

## Pod status troubleshooting

| Status                              | Meaning                             | Check                                                                         |
| ----------------------------------- | ----------------------------------- | ----------------------------------------------------------------------------- |
| `Pending`                           | Not scheduled                       | `describe pod`: resources, PVC, taints, node selectors                        |
| `ContainerCreating`                 | Pulling image or mounting volumes   | `describe pod` Events                                                         |
| `ImagePullBackOff` / `ErrImagePull` | Can't fetch the image               | Image name/tag typo, private registry (pull secret), kind: forgot `kind load` |
| `CrashLoopBackOff`                  | Starts, then crashes repeatedly     | `logs --previous`                                                             |
| `CreateContainerConfigError`        | Missing ConfigMap/Secret or bad key | `describe pod`: confirm they exist in that namespace                          |
| `OOMKilled`                         | Exceeded memory limit               | Raise the limit or fix the leak                                               |
| `Running` but `0/1` Ready           | Readiness probe failing             | Probe path/port, app startup time                                             |
| `Terminating` (stuck)               | Finalizer or node trouble           | `delete --grace-period=0 --force` as a last resort                            |
| `Evicted`                           | Node ran low on resources           | `describe node`, adjust requests                                              |
| `Completed`                         | Finished normally                   | Expected for Jobs                                                             |

### Service not working checklist

1. `kubectl get endpoints SVC`: empty means the selector doesn't match Pod labels.
2. `kubectl get pods --show-labels`: compare labels to the selector.
3. Is `targetPort` the port your app actually listens on?
4. Is the app bound to `0.0.0.0`, not `127.0.0.1`?
5. Test from inside the cluster with a temporary curl pod.

**Golden debugging trio:** `kubectl get pods`, then `kubectl describe pod NAME`, then `kubectl logs NAME`.

## Useful one-liners

```bash
kubectl get pods -A | grep -v Running                 # unhealthy pods
kubectl get pods -o custom-columns=NAME:.metadata.name,IMAGE:.spec.containers[*].image
kubectl get events -A --field-selector type=Warning
kubectl get deploy -o name | xargs -I{} kubectl rollout restart {}
kubectl delete pods --field-selector status.phase=Failed
kubectl config view --minify -o jsonpath='{..namespace}'   # current namespace
kubectl get secret SEC -o json | jq '.data | map_values(@base64d)'   # needs jq
```

## kind commands (your local cluster)

```bash
kind create cluster --name learn --image kindest/node:v1.34.0
kind get clusters
kind load docker-image IMAGE:TAG --name learn
kind delete cluster --name learn
docker stop learn-control-plane     # pause
docker start learn-control-plane    # resume
```

## OpenShift equivalents

| Kubernetes                                           | OpenShift                              |
| ---------------------------------------------------- | -------------------------------------- |
| `kubectl`                                            | `oc`                                   |
| `kubectl config set-context --current --namespace=X` | `oc project X`                         |
| `kubectl create ns X`                                | `oc new-project X`                     |
| Ingress                                              | `oc expose svc/NAME` (creates a Route) |
| `kubectl exec -it POD -- sh`                         | `oc rsh POD`                           |
| `kubectl run` / manual YAML                          | `oc new-app IMAGE_OR_GIT_URL`          |
| (login via kubeconfig)                               | `oc login --token=... --server=...`    |
