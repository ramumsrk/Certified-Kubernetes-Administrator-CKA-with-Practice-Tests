# 24. Lab - Pods
1. [Link](https://uklabs.kodekloud.com/topic/practice-test-pods-2/)
#### Command
```bash
kubectl get pod --namespace=default
```
#### Command
```bash
kubectl run nginx --image=nginx
```
```bash
kubectl create --filename=nginx-pod.yml
```
```yml
apiVersion: v1
kind: Pod
metadata:
    name: nginx
    namespace: default
    labels:
        app: nginx-pod-app
spec:
    containers:
    - name: nginx-container
      image: nginx
```