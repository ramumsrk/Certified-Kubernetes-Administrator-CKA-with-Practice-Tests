#### Command
```bash
kubectl get deployment --output=json
```
#### Command output
```json
{
  "apiVersion": "v1",
  "items": [
    {
      "apiVersion": "apps/v1",
      "kind": "Deployment",
      "metadata": {
        "annotations": {
          "deployment.kubernetes.io/revision": "1"
        },
        "creationTimestamp": "2026-12-17T06:54:10Z",
        "generation": 1,
        "labels": {
          "app": "nginx-app"
        },
        "name": "nginx-deployment",
        "namespace": "default",
        "resourceVersion": "5447",
        "uid": "c5af0dba-96fc-4c22-be33-75196744936b"
      },
      "spec": {
        "progressDeadlineSeconds": 600,
        "replicas": 4,
        "revisionHistoryLimit": 10,
        "selector": {
          "matchLabels": {
            "app": "nginx-app"
          }
        },
        "strategy": {
          "rollingUpdate": {
            "maxSurge": "25%",
            "maxUnavailable": "25%"
          },
          "type": "RollingUpdate"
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
        "availableReplicas": 4,
        "conditions": [
          {
            "lastTransitionTime": "2026-12-17T06:54:22Z",
            "lastUpdateTime": "2026-12-17T06:54:22Z",
            "message": "Deployment has minimum availability.",
            "reason": "MinimumReplicasAvailable",
            "status": "True",
            "type": "Available"
          },
          {
            "lastTransitionTime": "2026-12-17T06:54:10Z",
            "lastUpdateTime": "2026-12-17T06:54:24Z",
            "message": "ReplicaSet \"nginx-deployment-7c74c76d56\" has successfully progressed.",
            "reason": "NewReplicaSetAvailable",
            "status": "True",
            "type": "Progressing"
          }
        ],
        "observedGeneration": 1,
        "readyReplicas": 4,
        "replicas": 4,
        "terminatingReplicas": 0,
        "updatedReplicas": 4
      }
    }
  ],
  "kind": "List",
  "metadata": {
    "resourceVersion": ""
  }
}
```
