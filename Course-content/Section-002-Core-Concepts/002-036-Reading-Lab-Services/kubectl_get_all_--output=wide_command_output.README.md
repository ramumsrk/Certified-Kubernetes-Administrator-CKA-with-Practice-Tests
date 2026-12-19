#### Command
```bash
kubectl get all --output=wide
```
#### Command output
```bash
NAME                                    READY   STATUS    RESTARTS   AGE   IP           NODE                   NOMINATED NODE   READINESS GATES
pod/nginx-deployment-7c74c76d56-hls9b   1/1     Running   0          25s   10.244.2.6   cka-kodekloud-00-m03   <none>           <none>
pod/nginx-deployment-7c74c76d56-j27bd   1/1     Running   0          25s   10.244.0.5   cka-kodekloud-00       <none>           <none>
pod/nginx-deployment-7c74c76d56-lqg24   1/1     Running   0          25s   10.244.1.6   cka-kodekloud-00-m02   <none>           <none>
pod/nginx-deployment-7c74c76d56-tcm55   1/1     Running   0          25s   10.244.2.7   cka-kodekloud-00-m03   <none>           <none>
pod/nginx-deployment-7c74c76d56-tp5qt   1/1     Running   0          25s   10.244.1.5   cka-kodekloud-00-m02   <none>           <none>

NAME                    TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)        AGE     SELECTOR
service/kubernetes      ClusterIP   10.96.0.1        <none>        443/TCP        4h32m   <none>
service/nginx-service   NodePort    10.110.236.122   <none>        80:32767/TCP   25s     app=nginx-app

NAME                               READY   UP-TO-DATE   AVAILABLE   AGE   CONTAINERS        IMAGES                                            SELECTOR
deployment.apps/nginx-deployment   5/5     5            5           25s   nginx-container   docker.io/library/nginx:1.31.11-alpine3.24-slim   app=nginx-app

NAME                                          DESIRED   CURRENT   READY   AGE   CONTAINERS        IMAGES                                            SELECTOR
replicaset.apps/nginx-deployment-7c74c76d56   5         5         5       25s   nginx-container   docker.io/library/nginx:1.31.11-alpine3.24-slim   app=nginx-app,pod-template-hash=7c74c76d56
```
