#### Command
```bash
kubectl get replicationcontroller --output=json | jq
```
#### Command output
```json
{
  "apiVersion": "v1",
  "items": [
    {
      "apiVersion": "v1",
      "kind": "ReplicationController",
      "metadata": {
        "creationTimestamp": "2026-12-16T17:47:39Z",
        "generation": 1,
        "labels": {
          "app": "nginx-app"
        },
        "name": "nginx-replicationcontroller",
        "namespace": "default",
        "resourceVersion": "22702",
        "uid": "43480d5a-325a-46b5-9cca-03b07e94ac6a"
      },
      "spec": {
        "replicas": 2,
        "selector": {
          "app": "nginx-app"
        },
        "template": {
          "metadata": {
            "labels": {
              "app": "nginx-app"
            },
            "name": "nginx-pod",
            "namespace": "default"
          },
          "spec": {
            "containers": [
              {
                "image": "docker.io/library/nginx:1.31.11-alpine3.24-slim",
                "imagePullPolicy": "IfNotPresent",
                "name": "nginx-container",
                "resources": {},
                "terminationMessagePath": "/dev/termination-log",
                "terminationMessagePolicy": "File"
              }
            ],
            "dnsPolicy": "ClusterFirst",
            "restartPolicy": "Always",
            "schedulerName": "default-scheduler",
            "securityContext": {},
            "terminationGracePeriodSeconds": 30
          }
        }
      },
      "status": {
        "availableReplicas": 2,
        "fullyLabeledReplicas": 2,
        "observedGeneration": 1,
        "readyReplicas": 2,
        "replicas": 2
      }
    }
  ],
  "kind": "List",
  "metadata": {
    "resourceVersion": ""
  }
}
```
