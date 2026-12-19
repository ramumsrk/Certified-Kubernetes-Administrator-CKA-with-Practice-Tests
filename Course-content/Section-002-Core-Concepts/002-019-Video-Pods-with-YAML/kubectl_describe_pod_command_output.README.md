#### Command
```bash
kubectl describe pod nginx-pod --namespace=cka-kodekloud
```
#### Command output
```bash
Name:             nginx-pod
Namespace:        cka-kodekloud
Priority:         0
Service Account:  default
Node:             cka-kodekloud-m02/192.168.49.3
Start Time:       Tue, 17 Nov 2026 08:56:10 -0500
Labels:           app=nginx-pod-app
Annotations:      <none>
Status:           Running
IP:               10.244.1.2
IPs:
  IP:  10.244.1.2
Containers:
  nginx-container:
    Container ID:   containerd://7a149a1eaf44a6d1fbfb43b021bd78fd11f9988c4ba2fd30ca152a1d4cbd5daf
    Image:          docker.io/library/nginx:1.31-alpine3.24-slim
    Image ID:       docker.io/library/nginx@sha256:4c734d33ee731135dc9f2349914a34551c920f4451fca8bb05bf5880eb9079e8
    Port:           <none>
    Host Port:      <none>
    State:          Running
      Started:      Tue, 17 Nov 2026 08:56:18 -0500
    Ready:          True
    Restart Count:  0
    Environment:    <none>
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-gwgp7 (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True 
  Initialized                 True 
  Ready                       True 
  ContainersReady             True 
  PodScheduled                True 
Volumes:
  kube-api-access-gwgp7:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    Optional:                false
    DownwardAPI:             true
QoS Class:                   BestEffort
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type    Reason     Age   From               Message
  ----    ------     ----  ----               -------
  Normal  Scheduled  46s   default-scheduler  Successfully assigned cka-kodekloud/nginx-pod to cka-kodekloud-m02
  Normal  Pulling    45s   kubelet            spec.containers{nginx-container}: Pulling image "docker.io/library/nginx:1.31-alpine3.24-slim"
  Normal  Pulled     38s   kubelet            spec.containers{nginx-container}: Successfully pulled image "docker.io/library/nginx:1.31-alpine3.24-slim" in 6.74s (6.74s including waiting). Image size: 5818584 bytes.
  Normal  Created    38s   kubelet            spec.containers{nginx-container}: Container created
  Normal  Started    38s   kubelet            spec.containers{nginx-container}: Container started
```