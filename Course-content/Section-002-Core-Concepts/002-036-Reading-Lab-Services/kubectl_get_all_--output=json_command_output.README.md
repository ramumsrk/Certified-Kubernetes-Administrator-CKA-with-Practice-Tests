#### Command
```bash
kubectl get all --output=json | jq
```
#### Command output
```json
{
  "apiVersion": "v1",
  "items": [
    {
      "apiVersion": "v1",
      "kind": "Pod",
      "metadata": {
        "creationTimestamp": "2026-12-17T10:03:59Z",
        "generateName": "nginx-deployment-d4d87b9c-",
        "generation": 1,
        "labels": {
          "app": "nginx-app",
          "pod-template-hash": "d4d87b9c"
        },
        "name": "nginx-deployment-d4d87b9c-86jws",
        "namespace": "default",
        "ownerReferences": [
          {
            "apiVersion": "apps/v1",
            "blockOwnerDeletion": true,
            "controller": true,
            "kind": "ReplicaSet",
            "name": "nginx-deployment-d4d87b9c",
            "uid": "30343b2c-57e2-41c5-aac0-54029cc49e07"
          }
        ],
        "resourceVersion": "18455",
        "uid": "0d76f2b2-cb06-4524-b37d-bdbcfbe88ff4"
      },
      "spec": {
        "containers": [
          {
            "image": "docker.io/library/nginx-1.31.11-alpine3.24-slim",
            "imagePullPolicy": "Always",
            "name": "nginx-container",
            "resources": {},
            "terminationMessagePath": "/dev/termination-log",
            "terminationMessagePolicy": "File",
            "volumeMounts": [
              {
                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                "name": "kube-api-access-4vxx6",
                "readOnly": true
              }
            ]
          }
        ],
        "dnsPolicy": "ClusterFirst",
        "enableServiceLinks": true,
        "nodeName": "cka-kodekloud-00-m02",
        "preemptionPolicy": "PreemptLowerPriority",
        "priority": 0,
        "restartPolicy": "Always",
        "schedulerName": "default-scheduler",
        "securityContext": {},
        "serviceAccount": "default",
        "serviceAccountName": "default",
        "terminationGracePeriodSeconds": 30,
        "tolerations": [
          {
            "effect": "NoExecute",
            "key": "node.kubernetes.io/not-ready",
            "operator": "Exists",
            "tolerationSeconds": 300
          },
          {
            "effect": "NoExecute",
            "key": "node.kubernetes.io/unreachable",
            "operator": "Exists",
            "tolerationSeconds": 300
          }
        ],
        "volumes": [
          {
            "name": "kube-api-access-4vxx6",
            "projected": {
              "defaultMode": 420,
              "sources": [
                {
                  "serviceAccountToken": {
                    "expirationSeconds": 3607,
                    "path": "token"
                  }
                },
                {
                  "configMap": {
                    "items": [
                      {
                        "key": "ca.crt",
                        "path": "ca.crt"
                      }
                    ],
                    "name": "kube-root-ca.crt"
                  }
                },
                {
                  "downwardAPI": {
                    "items": [
                      {
                        "fieldRef": {
                          "apiVersion": "v1",
                          "fieldPath": "metadata.namespace"
                        },
                        "path": "namespace"
                      }
                    ]
                  }
                }
              ]
            }
          }
        ]
      },
      "status": {
        "conditions": [
          {
            "lastProbeTime": null,
            "lastTransitionTime": "2026-12-17T10:04:00Z",
            "observedGeneration": 1,
            "status": "True",
            "type": "PodReadyToStartContainers"
          },
          {
            "lastProbeTime": null,
            "lastTransitionTime": "2026-12-17T10:03:59Z",
            "observedGeneration": 1,
            "status": "True",
            "type": "Initialized"
          },
          {
            "lastProbeTime": null,
            "lastTransitionTime": "2026-12-17T10:03:59Z",
            "message": "containers with unready status: [nginx-container]",
            "observedGeneration": 1,
            "reason": "ContainersNotReady",
            "status": "False",
            "type": "Ready"
          },
          {
            "lastProbeTime": null,
            "lastTransitionTime": "2026-12-17T10:03:59Z",
            "message": "containers with unready status: [nginx-container]",
            "observedGeneration": 1,
            "reason": "ContainersNotReady",
            "status": "False",
            "type": "ContainersReady"
          },
          {
            "lastProbeTime": null,
            "lastTransitionTime": "2026-12-17T10:03:59Z",
            "observedGeneration": 1,
            "status": "True",
            "type": "PodScheduled"
          }
        ],
        "containerStatuses": [
          {
            "image": "docker.io/library/nginx-1.31.11-alpine3.24-slim",
            "imageID": "",
            "lastState": {},
            "name": "nginx-container",
            "ready": false,
            "restartCount": 0,
            "started": false,
            "state": {
              "waiting": {
                "message": "Back-off pulling image \"docker.io/library/nginx-1.31.11-alpine3.24-slim\": ErrImagePull: failed to pull and unpack image \"docker.io/library/nginx-1.31.11-alpine3.24-slim:latest\": failed to resolve reference \"docker.io/library/nginx-1.31.11-alpine3.24-slim:latest\": pull access denied, repository does not exist or may require authorization: server message: insufficient_scope: authorization failed",
                "reason": "ImagePullBackOff"
              }
            },
            "volumeMounts": [
              {
                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                "name": "kube-api-access-4vxx6",
                "readOnly": true,
                "recursiveReadOnly": "Disabled"
              }
            ]
          }
        ],
        "hostIP": "192.168.49.3",
        "hostIPs": [
          {
            "ip": "192.168.49.3"
          }
        ],
        "observedGeneration": 1,
        "phase": "Pending",
        "podIP": "10.244.1.4",
        "podIPs": [
          {
            "ip": "10.244.1.4"
          }
        ],
        "qosClass": "BestEffort",
        "resources": {},
        "startTime": "2026-12-17T10:03:59Z"
      }
    },
    {
      "apiVersion": "v1",
      "kind": "Pod",
      "metadata": {
        "creationTimestamp": "2026-12-17T10:03:59Z",
        "generateName": "nginx-deployment-d4d87b9c-",
        "generation": 1,
        "labels": {
          "app": "nginx-app",
          "pod-template-hash": "d4d87b9c"
        },
        "name": "nginx-deployment-d4d87b9c-c5cmq",
        "namespace": "default",
        "ownerReferences": [
          {
            "apiVersion": "apps/v1",
            "blockOwnerDeletion": true,
            "controller": true,
            "kind": "ReplicaSet",
            "name": "nginx-deployment-d4d87b9c",
            "uid": "30343b2c-57e2-41c5-aac0-54029cc49e07"
          }
        ],
        "resourceVersion": "18450",
        "uid": "1ab3fd88-228b-4271-b96f-c44fdc7c72a1"
      },
      "spec": {
        "containers": [
          {
            "image": "docker.io/library/nginx-1.31.11-alpine3.24-slim",
            "imagePullPolicy": "Always",
            "name": "nginx-container",
            "resources": {},
            "terminationMessagePath": "/dev/termination-log",
            "terminationMessagePolicy": "File",
            "volumeMounts": [
              {
                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                "name": "kube-api-access-dxdfx",
                "readOnly": true
              }
            ]
          }
        ],
        "dnsPolicy": "ClusterFirst",
        "enableServiceLinks": true,
        "nodeName": "cka-kodekloud-00",
        "preemptionPolicy": "PreemptLowerPriority",
        "priority": 0,
        "restartPolicy": "Always",
        "schedulerName": "default-scheduler",
        "securityContext": {},
        "serviceAccount": "default",
        "serviceAccountName": "default",
        "terminationGracePeriodSeconds": 30,
        "tolerations": [
          {
            "effect": "NoExecute",
            "key": "node.kubernetes.io/not-ready",
            "operator": "Exists",
            "tolerationSeconds": 300
          },
          {
            "effect": "NoExecute",
            "key": "node.kubernetes.io/unreachable",
            "operator": "Exists",
            "tolerationSeconds": 300
          }
        ],
        "volumes": [
          {
            "name": "kube-api-access-dxdfx",
            "projected": {
              "defaultMode": 420,
              "sources": [
                {
                  "serviceAccountToken": {
                    "expirationSeconds": 3607,
                    "path": "token"
                  }
                },
                {
                  "configMap": {
                    "items": [
                      {
                        "key": "ca.crt",
                        "path": "ca.crt"
                      }
                    ],
                    "name": "kube-root-ca.crt"
                  }
                },
                {
                  "downwardAPI": {
                    "items": [
                      {
                        "fieldRef": {
                          "apiVersion": "v1",
                          "fieldPath": "metadata.namespace"
                        },
                        "path": "namespace"
                      }
                    ]
                  }
                }
              ]
            }
          }
        ]
      },
      "status": {
        "conditions": [
          {
            "lastProbeTime": null,
            "lastTransitionTime": "2026-12-17T10:04:00Z",
            "observedGeneration": 1,
            "status": "True",
            "type": "PodReadyToStartContainers"
          },
          {
            "lastProbeTime": null,
            "lastTransitionTime": "2026-12-17T10:03:59Z",
            "observedGeneration": 1,
            "status": "True",
            "type": "Initialized"
          },
          {
            "lastProbeTime": null,
            "lastTransitionTime": "2026-12-17T10:03:59Z",
            "message": "containers with unready status: [nginx-container]",
            "observedGeneration": 1,
            "reason": "ContainersNotReady",
            "status": "False",
            "type": "Ready"
          },
          {
            "lastProbeTime": null,
            "lastTransitionTime": "2026-12-17T10:03:59Z",
            "message": "containers with unready status: [nginx-container]",
            "observedGeneration": 1,
            "reason": "ContainersNotReady",
            "status": "False",
            "type": "ContainersReady"
          },
          {
            "lastProbeTime": null,
            "lastTransitionTime": "2026-12-17T10:03:59Z",
            "observedGeneration": 1,
            "status": "True",
            "type": "PodScheduled"
          }
        ],
        "containerStatuses": [
          {
            "image": "docker.io/library/nginx-1.31.11-alpine3.24-slim",
            "imageID": "",
            "lastState": {},
            "name": "nginx-container",
            "ready": false,
            "restartCount": 0,
            "started": false,
            "state": {
              "waiting": {
                "message": "Back-off pulling image \"docker.io/library/nginx-1.31.11-alpine3.24-slim\": ErrImagePull: failed to pull and unpack image \"docker.io/library/nginx-1.31.11-alpine3.24-slim:latest\": failed to resolve reference \"docker.io/library/nginx-1.31.11-alpine3.24-slim:latest\": pull access denied, repository does not exist or may require authorization: server message: insufficient_scope: authorization failed",
                "reason": "ImagePullBackOff"
              }
            },
            "volumeMounts": [
              {
                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                "name": "kube-api-access-dxdfx",
                "readOnly": true,
                "recursiveReadOnly": "Disabled"
              }
            ]
          }
        ],
        "hostIP": "192.168.49.2",
        "hostIPs": [
          {
            "ip": "192.168.49.2"
          }
        ],
        "observedGeneration": 1,
        "phase": "Pending",
        "podIP": "10.244.0.4",
        "podIPs": [
          {
            "ip": "10.244.0.4"
          }
        ],
        "qosClass": "BestEffort",
        "resources": {},
        "startTime": "2026-12-17T10:03:59Z"
      }
    },
    {
      "apiVersion": "v1",
      "kind": "Pod",
      "metadata": {
        "creationTimestamp": "2026-12-17T10:03:59Z",
        "generateName": "nginx-deployment-d4d87b9c-",
        "generation": 1,
        "labels": {
          "app": "nginx-app",
          "pod-template-hash": "d4d87b9c"
        },
        "name": "nginx-deployment-d4d87b9c-hwdw4",
        "namespace": "default",
        "ownerReferences": [
          {
            "apiVersion": "apps/v1",
            "blockOwnerDeletion": true,
            "controller": true,
            "kind": "ReplicaSet",
            "name": "nginx-deployment-d4d87b9c",
            "uid": "30343b2c-57e2-41c5-aac0-54029cc49e07"
          }
        ],
        "resourceVersion": "18457",
        "uid": "728d888c-4b71-42ee-bd66-ae4452d16fd2"
      },
      "spec": {
        "containers": [
          {
            "image": "docker.io/library/nginx-1.31.11-alpine3.24-slim",
            "imagePullPolicy": "Always",
            "name": "nginx-container",
            "resources": {},
            "terminationMessagePath": "/dev/termination-log",
            "terminationMessagePolicy": "File",
            "volumeMounts": [
              {
                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                "name": "kube-api-access-95pdb",
                "readOnly": true
              }
            ]
          }
        ],
        "dnsPolicy": "ClusterFirst",
        "enableServiceLinks": true,
        "nodeName": "cka-kodekloud-00-m02",
        "preemptionPolicy": "PreemptLowerPriority",
        "priority": 0,
        "restartPolicy": "Always",
        "schedulerName": "default-scheduler",
        "securityContext": {},
        "serviceAccount": "default",
        "serviceAccountName": "default",
        "terminationGracePeriodSeconds": 30,
        "tolerations": [
          {
            "effect": "NoExecute",
            "key": "node.kubernetes.io/not-ready",
            "operator": "Exists",
            "tolerationSeconds": 300
          },
          {
            "effect": "NoExecute",
            "key": "node.kubernetes.io/unreachable",
            "operator": "Exists",
            "tolerationSeconds": 300
          }
        ],
        "volumes": [
          {
            "name": "kube-api-access-95pdb",
            "projected": {
              "defaultMode": 420,
              "sources": [
                {
                  "serviceAccountToken": {
                    "expirationSeconds": 3607,
                    "path": "token"
                  }
                },
                {
                  "configMap": {
                    "items": [
                      {
                        "key": "ca.crt",
                        "path": "ca.crt"
                      }
                    ],
                    "name": "kube-root-ca.crt"
                  }
                },
                {
                  "downwardAPI": {
                    "items": [
                      {
                        "fieldRef": {
                          "apiVersion": "v1",
                          "fieldPath": "metadata.namespace"
                        },
                        "path": "namespace"
                      }
                    ]
                  }
                }
              ]
            }
          }
        ]
      },
      "status": {
        "conditions": [
          {
            "lastProbeTime": null,
            "lastTransitionTime": "2026-12-17T10:04:00Z",
            "observedGeneration": 1,
            "status": "True",
            "type": "PodReadyToStartContainers"
          },
          {
            "lastProbeTime": null,
            "lastTransitionTime": "2026-12-17T10:03:59Z",
            "observedGeneration": 1,
            "status": "True",
            "type": "Initialized"
          },
          {
            "lastProbeTime": null,
            "lastTransitionTime": "2026-12-17T10:03:59Z",
            "message": "containers with unready status: [nginx-container]",
            "observedGeneration": 1,
            "reason": "ContainersNotReady",
            "status": "False",
            "type": "Ready"
          },
          {
            "lastProbeTime": null,
            "lastTransitionTime": "2026-12-17T10:03:59Z",
            "message": "containers with unready status: [nginx-container]",
            "observedGeneration": 1,
            "reason": "ContainersNotReady",
            "status": "False",
            "type": "ContainersReady"
          },
          {
            "lastProbeTime": null,
            "lastTransitionTime": "2026-12-17T10:03:59Z",
            "observedGeneration": 1,
            "status": "True",
            "type": "PodScheduled"
          }
        ],
        "containerStatuses": [
          {
            "image": "docker.io/library/nginx-1.31.11-alpine3.24-slim",
            "imageID": "",
            "lastState": {},
            "name": "nginx-container",
            "ready": false,
            "restartCount": 0,
            "started": false,
            "state": {
              "waiting": {
                "message": "Back-off pulling image \"docker.io/library/nginx-1.31.11-alpine3.24-slim\": ErrImagePull: failed to pull and unpack image \"docker.io/library/nginx-1.31.11-alpine3.24-slim:latest\": failed to resolve reference \"docker.io/library/nginx-1.31.11-alpine3.24-slim:latest\": pull access denied, repository does not exist or may require authorization: server message: insufficient_scope: authorization failed",
                "reason": "ImagePullBackOff"
              }
            },
            "volumeMounts": [
              {
                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                "name": "kube-api-access-95pdb",
                "readOnly": true,
                "recursiveReadOnly": "Disabled"
              }
            ]
          }
        ],
        "hostIP": "192.168.49.3",
        "hostIPs": [
          {
            "ip": "192.168.49.3"
          }
        ],
        "observedGeneration": 1,
        "phase": "Pending",
        "podIP": "10.244.1.3",
        "podIPs": [
          {
            "ip": "10.244.1.3"
          }
        ],
        "qosClass": "BestEffort",
        "resources": {},
        "startTime": "2026-12-17T10:03:59Z"
      }
    },
    {
      "apiVersion": "v1",
      "kind": "Pod",
      "metadata": {
        "creationTimestamp": "2026-12-17T10:03:59Z",
        "generateName": "nginx-deployment-d4d87b9c-",
        "generation": 1,
        "labels": {
          "app": "nginx-app",
          "pod-template-hash": "d4d87b9c"
        },
        "name": "nginx-deployment-d4d87b9c-mp66r",
        "namespace": "default",
        "ownerReferences": [
          {
            "apiVersion": "apps/v1",
            "blockOwnerDeletion": true,
            "controller": true,
            "kind": "ReplicaSet",
            "name": "nginx-deployment-d4d87b9c",
            "uid": "30343b2c-57e2-41c5-aac0-54029cc49e07"
          }
        ],
        "resourceVersion": "18471",
        "uid": "e246c457-cbfb-4356-852b-f011903c0a18"
      },
      "spec": {
        "containers": [
          {
            "image": "docker.io/library/nginx-1.31.11-alpine3.24-slim",
            "imagePullPolicy": "Always",
            "name": "nginx-container",
            "resources": {},
            "terminationMessagePath": "/dev/termination-log",
            "terminationMessagePolicy": "File",
            "volumeMounts": [
              {
                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                "name": "kube-api-access-kmhr9",
                "readOnly": true
              }
            ]
          }
        ],
        "dnsPolicy": "ClusterFirst",
        "enableServiceLinks": true,
        "nodeName": "cka-kodekloud-00-m03",
        "preemptionPolicy": "PreemptLowerPriority",
        "priority": 0,
        "restartPolicy": "Always",
        "schedulerName": "default-scheduler",
        "securityContext": {},
        "serviceAccount": "default",
        "serviceAccountName": "default",
        "terminationGracePeriodSeconds": 30,
        "tolerations": [
          {
            "effect": "NoExecute",
            "key": "node.kubernetes.io/not-ready",
            "operator": "Exists",
            "tolerationSeconds": 300
          },
          {
            "effect": "NoExecute",
            "key": "node.kubernetes.io/unreachable",
            "operator": "Exists",
            "tolerationSeconds": 300
          }
        ],
        "volumes": [
          {
            "name": "kube-api-access-kmhr9",
            "projected": {
              "defaultMode": 420,
              "sources": [
                {
                  "serviceAccountToken": {
                    "expirationSeconds": 3607,
                    "path": "token"
                  }
                },
                {
                  "configMap": {
                    "items": [
                      {
                        "key": "ca.crt",
                        "path": "ca.crt"
                      }
                    ],
                    "name": "kube-root-ca.crt"
                  }
                },
                {
                  "downwardAPI": {
                    "items": [
                      {
                        "fieldRef": {
                          "apiVersion": "v1",
                          "fieldPath": "metadata.namespace"
                        },
                        "path": "namespace"
                      }
                    ]
                  }
                }
              ]
            }
          }
        ]
      },
      "status": {
        "conditions": [
          {
            "lastProbeTime": null,
            "lastTransitionTime": "2026-12-17T10:04:00Z",
            "observedGeneration": 1,
            "status": "True",
            "type": "PodReadyToStartContainers"
          },
          {
            "lastProbeTime": null,
            "lastTransitionTime": "2026-12-17T10:03:59Z",
            "observedGeneration": 1,
            "status": "True",
            "type": "Initialized"
          },
          {
            "lastProbeTime": null,
            "lastTransitionTime": "2026-12-17T10:03:59Z",
            "message": "containers with unready status: [nginx-container]",
            "observedGeneration": 1,
            "reason": "ContainersNotReady",
            "status": "False",
            "type": "Ready"
          },
          {
            "lastProbeTime": null,
            "lastTransitionTime": "2026-12-17T10:03:59Z",
            "message": "containers with unready status: [nginx-container]",
            "observedGeneration": 1,
            "reason": "ContainersNotReady",
            "status": "False",
            "type": "ContainersReady"
          },
          {
            "lastProbeTime": null,
            "lastTransitionTime": "2026-12-17T10:03:59Z",
            "observedGeneration": 1,
            "status": "True",
            "type": "PodScheduled"
          }
        ],
        "containerStatuses": [
          {
            "image": "docker.io/library/nginx-1.31.11-alpine3.24-slim",
            "imageID": "",
            "lastState": {},
            "name": "nginx-container",
            "ready": false,
            "restartCount": 0,
            "started": false,
            "state": {
              "waiting": {
                "message": "Back-off pulling image \"docker.io/library/nginx-1.31.11-alpine3.24-slim\": ErrImagePull: failed to pull and unpack image \"docker.io/library/nginx-1.31.11-alpine3.24-slim:latest\": failed to resolve reference \"docker.io/library/nginx-1.31.11-alpine3.24-slim:latest\": pull access denied, repository does not exist or may require authorization: server message: insufficient_scope: authorization failed",
                "reason": "ImagePullBackOff"
              }
            },
            "volumeMounts": [
              {
                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                "name": "kube-api-access-kmhr9",
                "readOnly": true,
                "recursiveReadOnly": "Disabled"
              }
            ]
          }
        ],
        "hostIP": "192.168.49.4",
        "hostIPs": [
          {
            "ip": "192.168.49.4"
          }
        ],
        "observedGeneration": 1,
        "phase": "Pending",
        "podIP": "10.244.2.5",
        "podIPs": [
          {
            "ip": "10.244.2.5"
          }
        ],
        "qosClass": "BestEffort",
        "resources": {},
        "startTime": "2026-12-17T10:03:59Z"
      }
    },
    {
      "apiVersion": "v1",
      "kind": "Pod",
      "metadata": {
        "creationTimestamp": "2026-12-17T10:03:59Z",
        "generateName": "nginx-deployment-d4d87b9c-",
        "generation": 1,
        "labels": {
          "app": "nginx-app",
          "pod-template-hash": "d4d87b9c"
        },
        "name": "nginx-deployment-d4d87b9c-wfkd9",
        "namespace": "default",
        "ownerReferences": [
          {
            "apiVersion": "apps/v1",
            "blockOwnerDeletion": true,
            "controller": true,
            "kind": "ReplicaSet",
            "name": "nginx-deployment-d4d87b9c",
            "uid": "30343b2c-57e2-41c5-aac0-54029cc49e07"
          }
        ],
        "resourceVersion": "18444",
        "uid": "1557e6c4-f0d9-4536-a180-bfe5ebff55bf"
      },
      "spec": {
        "containers": [
          {
            "image": "docker.io/library/nginx-1.31.11-alpine3.24-slim",
            "imagePullPolicy": "Always",
            "name": "nginx-container",
            "resources": {},
            "terminationMessagePath": "/dev/termination-log",
            "terminationMessagePolicy": "File",
            "volumeMounts": [
              {
                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                "name": "kube-api-access-drbfc",
                "readOnly": true
              }
            ]
          }
        ],
        "dnsPolicy": "ClusterFirst",
        "enableServiceLinks": true,
        "nodeName": "cka-kodekloud-00-m03",
        "preemptionPolicy": "PreemptLowerPriority",
        "priority": 0,
        "restartPolicy": "Always",
        "schedulerName": "default-scheduler",
        "securityContext": {},
        "serviceAccount": "default",
        "serviceAccountName": "default",
        "terminationGracePeriodSeconds": 30,
        "tolerations": [
          {
            "effect": "NoExecute",
            "key": "node.kubernetes.io/not-ready",
            "operator": "Exists",
            "tolerationSeconds": 300
          },
          {
            "effect": "NoExecute",
            "key": "node.kubernetes.io/unreachable",
            "operator": "Exists",
            "tolerationSeconds": 300
          }
        ],
        "volumes": [
          {
            "name": "kube-api-access-drbfc",
            "projected": {
              "defaultMode": 420,
              "sources": [
                {
                  "serviceAccountToken": {
                    "expirationSeconds": 3607,
                    "path": "token"
                  }
                },
                {
                  "configMap": {
                    "items": [
                      {
                        "key": "ca.crt",
                        "path": "ca.crt"
                      }
                    ],
                    "name": "kube-root-ca.crt"
                  }
                },
                {
                  "downwardAPI": {
                    "items": [
                      {
                        "fieldRef": {
                          "apiVersion": "v1",
                          "fieldPath": "metadata.namespace"
                        },
                        "path": "namespace"
                      }
                    ]
                  }
                }
              ]
            }
          }
        ]
      },
      "status": {
        "conditions": [
          {
            "lastProbeTime": null,
            "lastTransitionTime": "2026-12-17T10:04:00Z",
            "observedGeneration": 1,
            "status": "True",
            "type": "PodReadyToStartContainers"
          },
          {
            "lastProbeTime": null,
            "lastTransitionTime": "2026-12-17T10:03:59Z",
            "observedGeneration": 1,
            "status": "True",
            "type": "Initialized"
          },
          {
            "lastProbeTime": null,
            "lastTransitionTime": "2026-12-17T10:03:59Z",
            "message": "containers with unready status: [nginx-container]",
            "observedGeneration": 1,
            "reason": "ContainersNotReady",
            "status": "False",
            "type": "Ready"
          },
          {
            "lastProbeTime": null,
            "lastTransitionTime": "2026-12-17T10:03:59Z",
            "message": "containers with unready status: [nginx-container]",
            "observedGeneration": 1,
            "reason": "ContainersNotReady",
            "status": "False",
            "type": "ContainersReady"
          },
          {
            "lastProbeTime": null,
            "lastTransitionTime": "2026-12-17T10:03:59Z",
            "observedGeneration": 1,
            "status": "True",
            "type": "PodScheduled"
          }
        ],
        "containerStatuses": [
          {
            "image": "docker.io/library/nginx-1.31.11-alpine3.24-slim",
            "imageID": "",
            "lastState": {},
            "name": "nginx-container",
            "ready": false,
            "restartCount": 0,
            "started": false,
            "state": {
              "waiting": {
                "message": "Back-off pulling image \"docker.io/library/nginx-1.31.11-alpine3.24-slim\": ErrImagePull: failed to pull and unpack image \"docker.io/library/nginx-1.31.11-alpine3.24-slim:latest\": failed to resolve reference \"docker.io/library/nginx-1.31.11-alpine3.24-slim:latest\": pull access denied, repository does not exist or may require authorization: server message: insufficient_scope: authorization failed",
                "reason": "ImagePullBackOff"
              }
            },
            "volumeMounts": [
              {
                "mountPath": "/var/run/secrets/kubernetes.io/serviceaccount",
                "name": "kube-api-access-drbfc",
                "readOnly": true,
                "recursiveReadOnly": "Disabled"
              }
            ]
          }
        ],
        "hostIP": "192.168.49.4",
        "hostIPs": [
          {
            "ip": "192.168.49.4"
          }
        ],
        "observedGeneration": 1,
        "phase": "Pending",
        "podIP": "10.244.2.4",
        "podIPs": [
          {
            "ip": "10.244.2.4"
          }
        ],
        "qosClass": "BestEffort",
        "resources": {},
        "startTime": "2026-12-17T10:03:59Z"
      }
    },
    {
      "apiVersion": "v1",
      "kind": "Service",
      "metadata": {
        "creationTimestamp": "2026-12-17T05:39:52Z",
        "labels": {
          "component": "apiserver",
          "provider": "kubernetes"
        },
        "name": "kubernetes",
        "namespace": "default",
        "resourceVersion": "257",
        "uid": "29475ada-60ca-4d17-bfbe-1c5170e57fe7"
      },
      "spec": {
        "clusterIP": "10.96.0.1",
        "clusterIPs": [
          "10.96.0.1"
        ],
        "internalTrafficPolicy": "Cluster",
        "ipFamilies": [
          "IPv4"
        ],
        "ipFamilyPolicy": "SingleStack",
        "ports": [
          {
            "name": "https",
            "port": 443,
            "protocol": "TCP",
            "targetPort": 8443
          }
        ],
        "sessionAffinity": "None",
        "type": "ClusterIP"
      },
      "status": {
        "loadBalancer": {}
      }
    },
    {
      "apiVersion": "v1",
      "kind": "Service",
      "metadata": {
        "creationTimestamp": "2026-12-17T10:07:49Z",
        "labels": {
          "app": "nginx-app"
        },
        "name": "nginx-service",
        "namespace": "default",
        "resourceVersion": "18503",
        "uid": "ef386c05-9f48-497d-93c6-aad05fa9edff"
      },
      "spec": {
        "clusterIP": "10.103.7.3",
        "clusterIPs": [
          "10.103.7.3"
        ],
        "externalTrafficPolicy": "Cluster",
        "internalTrafficPolicy": "Cluster",
        "ipFamilies": [
          "IPv4"
        ],
        "ipFamilyPolicy": "SingleStack",
        "ports": [
          {
            "nodePort": 32767,
            "port": 80,
            "protocol": "TCP",
            "targetPort": 80
          }
        ],
        "selector": {
          "app": "nginx-app"
        },
        "sessionAffinity": "None",
        "type": "NodePort"
      },
      "status": {
        "loadBalancer": {}
      }
    },
    {
      "apiVersion": "apps/v1",
      "kind": "Deployment",
      "metadata": {
        "annotations": {
          "deployment.kubernetes.io/revision": "1"
        },
        "creationTimestamp": "2026-12-17T10:03:59Z",
        "generation": 1,
        "labels": {
          "app": "nginx-app"
        },
        "name": "nginx-deployment",
        "namespace": "default",
        "resourceVersion": "17981",
        "uid": "a6b8c1fd-2842-4559-a84d-dfc66968598d"
      },
      "spec": {
        "progressDeadlineSeconds": 600,
        "replicas": 5,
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
                "image": "docker.io/library/nginx-1.31.11-alpine3.24-slim",
                "imagePullPolicy": "Always",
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
        "conditions": [
          {
            "lastTransitionTime": "2026-12-17T10:03:59Z",
            "lastUpdateTime": "2026-12-17T10:03:59Z",
            "message": "Deployment does not have minimum availability.",
            "reason": "MinimumReplicasUnavailable",
            "status": "False",
            "type": "Available"
          },
          {
            "lastTransitionTime": "2026-12-17T10:03:59Z",
            "lastUpdateTime": "2026-12-17T10:03:59Z",
            "message": "ReplicaSet \"nginx-deployment-d4d87b9c\" is progressing.",
            "reason": "ReplicaSetUpdated",
            "status": "True",
            "type": "Progressing"
          }
        ],
        "observedGeneration": 1,
        "replicas": 5,
        "terminatingReplicas": 0,
        "unavailableReplicas": 5,
        "updatedReplicas": 5
      }
    },
    {
      "apiVersion": "apps/v1",
      "kind": "ReplicaSet",
      "metadata": {
        "annotations": {
          "deployment.kubernetes.io/desired-replicas": "5",
          "deployment.kubernetes.io/max-replicas": "7",
          "deployment.kubernetes.io/revision": "1"
        },
        "creationTimestamp": "2026-12-17T10:03:59Z",
        "generation": 1,
        "labels": {
          "app": "nginx-app",
          "pod-template-hash": "d4d87b9c"
        },
        "name": "nginx-deployment-d4d87b9c",
        "namespace": "default",
        "ownerReferences": [
          {
            "apiVersion": "apps/v1",
            "blockOwnerDeletion": true,
            "controller": true,
            "kind": "Deployment",
            "name": "nginx-deployment",
            "uid": "a6b8c1fd-2842-4559-a84d-dfc66968598d"
          }
        ],
        "resourceVersion": "17976",
        "uid": "30343b2c-57e2-41c5-aac0-54029cc49e07"
      },
      "spec": {
        "replicas": 5,
        "selector": {
          "matchLabels": {
            "app": "nginx-app",
            "pod-template-hash": "d4d87b9c"
          }
        },
        "template": {
          "metadata": {
            "labels": {
              "app": "nginx-app",
              "pod-template-hash": "d4d87b9c"
            },
            "name": "nginx-pod",
            "namespace": "default"
          },
          "spec": {
            "containers": [
              {
                "image": "docker.io/library/nginx-1.31.11-alpine3.24-slim",
                "imagePullPolicy": "Always",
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
        "fullyLabeledReplicas": 5,
        "observedGeneration": 1,
        "replicas": 5,
        "terminatingReplicas": 0
      }
    }
  ],
  "kind": "List",
  "metadata": {
    "resourceVersion": ""
  }
}
```
