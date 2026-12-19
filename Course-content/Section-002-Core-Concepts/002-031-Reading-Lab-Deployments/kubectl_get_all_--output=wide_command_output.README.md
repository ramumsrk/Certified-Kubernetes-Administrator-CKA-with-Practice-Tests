#### Command
```bash
kubectl get all --output=wide
```
#### Command output
```bash
NAME                                    READY   STATUS    RESTARTS   AGE   IP           NODE                   NOMINATED NODE   READINESS GATES
pod/nginx-deployment-7c74c76d56-29rp6   1/1     Running   0          26s   10.244.1.2   cka-kodekloud-00-m02   <none>           <none>
pod/nginx-deployment-7c74c76d56-5vwg6   1/1     Running   0          26s   10.244.0.3   cka-kodekloud-00       <none>           <none>
pod/nginx-deployment-7c74c76d56-hrnqn   1/1     Running   0          26s   10.244.2.3   cka-kodekloud-00-m03   <none>           <none>
pod/nginx-deployment-7c74c76d56-tr5qf   1/1     Running   0          26s   10.244.2.2   cka-kodekloud-00-m03   <none>           <none>

NAME                 TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE   SELECTOR
service/kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   74m   <none>

NAME                               READY   UP-TO-DATE   AVAILABLE   AGE   CONTAINERS        IMAGES                                            SELECTOR
deployment.apps/nginx-deployment   4/4     4            4           26s   nginx-container   docker.io/library/nginx:1.31.11-alpine3.24-slim   app=nginx-app

NAME                                          DESIRED   CURRENT   READY   AGE   CONTAINERS        IMAGES                                            SELECTOR
replicaset.apps/nginx-deployment-7c74c76d56   4         4         4       26s   nginx-container   docker.io/library/nginx:1.31.11-alpine3.24-slim   app=nginx-app,pod-template-hash=7c74c76d56
```
