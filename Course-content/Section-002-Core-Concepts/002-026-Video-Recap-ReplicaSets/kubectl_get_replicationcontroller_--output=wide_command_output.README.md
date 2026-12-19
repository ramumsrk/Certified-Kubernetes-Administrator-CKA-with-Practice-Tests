#### Command
```bash
kubectl get replicationcontroller --output=wide
```
#### Command output
```bash
NAME                          DESIRED   CURRENT   READY   AGE     CONTAINERS        IMAGES                                            SELECTOR
nginx-replicationcontroller   2         2         2       9m42s   nginx-container   docker.io/library/nginx:1.31.11-alpine3.24-slim   app=nginx-app
```