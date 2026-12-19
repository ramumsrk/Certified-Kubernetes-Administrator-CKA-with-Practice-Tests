#### Command
```bash
minikube status -n '' -o json
```
#### Command output
```json
[
  {
    "Name": "cka-kodekloud-00",
    "Host": "Running",
    "Kubelet": "Running",
    "APIServer": "Running",
    "Kubeconfig": "Configured",
    "Worker": false
  },
  {
    "Name": "cka-kodekloud-00-m02",
    "Host": "Running",
    "Kubelet": "Running",
    "APIServer": "Irrelevant",
    "Kubeconfig": "Irrelevant",
    "Worker": true
  },
  {
    "Name": "cka-kodekloud-00-m03",
    "Host": "Running",
    "Kubelet": "Running",
    "APIServer": "Irrelevant",
    "Kubeconfig": "Irrelevant",
    "Worker": true
  }
]
```
