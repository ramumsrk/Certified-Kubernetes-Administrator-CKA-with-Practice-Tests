# 26. Recap - ReplicaSets
1. replication-controller , ReplicaSet
#### Command
```yml
---
apiVersion: v1
kind: ReplicationController
metadata:
    name: nginx-replicationcontroller
    namespace: default
    labels:
        app: nginx-app
spec:
    replicas: 2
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
              image: docker.io/library/nginx:1.31.11-alpine3.24-slim
```
```bash
kubectl create --filename=/run/media/ramumsrk/cruzer_micro/Certified-Kubernetes-Administrator-CKA-with-Practice-Tests/Course-content/Section-002-Core-Concepts/002-026-Video-Recap-ReplicaSets/nginx-replicationcontroller.yml --dry-run=none
```
#### Command output
```bash
Error from server (BadRequest): error when creating "/run/media/ramumsrk/cruzer_micro/Certified-Kubernetes-Administrator-CKA-with-Practice-Tests/Course-content/Section-002-Core-Concepts/002-026-Video-Recap-ReplicaSets/nginx-replicationcontroller.yml": ReplicationController in version "v1" cannot be handled as a ReplicationController: json: cannot unmarshal object into Go struct field ReplicationControllerSpec.spec.selector of type string
```
#### Command
```yml
---
apiVersion: v1
kind: ReplicationController
metadata:
    name: nginx-replicationcontroller
    namespace: default
    labels:
        app: nginx-app
spec:
    replicas: 2
    selector:
    template:
        metadata:
            name: nginx-pod
            namespace: default
            labels:
                app: nginx-app
        spec:
            containers:
            - name: nginx-container
              image: docker.io/library/nginx:1.31.11-alpine3.24-slim
```
```bash
kubectl create --filename=/run/media/ramumsrk/cruzer_micro/Certified-Kubernetes-Administrator-CKA-with-Practice-Tests/Course-content/Section-002-Core-Concepts/002-026-Video-Recap-ReplicaSets/nginx-replicationcontroller.yml --dry-run=none
```
#### Command output
```bash
replicationcontroller/nginx-replicationcontroller created
```