# 28. Lab Solution - ReplicaSets (optional)
#### Command
```bash
kubectl get pod --namespace=default --output=wide
```
#### Command
```bash
kubectl get replicasets -n default -o wide
```
#### Command
```bash
kubectl get rs -n default -o wide
```
#### Command
```bash
kubectl describe replicaset new-replica-set
```
#### Command
```yml
apiVersion: apps/v1
kind: ReplicaSets
metadata:
    name: replicaset-1
    namespace: default
    labels:
        app: nginx-app
spec:
    replicas: 4
    selector:
        matchLabels:
            app: nginx-app
    template:
        metadata:
            name: nginx-pod
            namespace: default
            labels:
                app: nginx-app
        spec:
            containers:
            - name: nginx-container
              image: docker.io/library/nginx
```