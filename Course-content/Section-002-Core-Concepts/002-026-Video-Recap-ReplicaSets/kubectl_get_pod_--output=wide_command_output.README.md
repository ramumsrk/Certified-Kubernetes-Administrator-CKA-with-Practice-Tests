#### Command
```bash
kubectl get pod --output=wide
```
#### Command output
```bash
NAME                                READY   STATUS    RESTARTS   AGE   IP           NODE                NOMINATED NODE   READINESS GATES
nginx-replicationcontroller-nwjt5   1/1     Running   0          12m   10.244.1.3   cka-kodekloud-m02   <none>           <none>
nginx-replicationcontroller-tqz7r   1/1     Running   0          12m   10.244.0.3   cka-kodekloud       <none>           <none>
```
