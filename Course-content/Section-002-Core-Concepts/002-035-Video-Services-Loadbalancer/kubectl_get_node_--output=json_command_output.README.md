#### Command
```bash
kubectl get node --output=json | jq
```
#### Command output
```json
{
  "apiVersion": "v1",
  "items": [
    {
      "apiVersion": "v1",
      "kind": "Node",
      "metadata": {
        "annotations": {
          "node.alpha.kubernetes.io/ttl": "0",
          "volumes.kubernetes.io/controller-managed-attach-detach": "true"
        },
        "creationTimestamp": "2026-12-17T05:39:45Z",
        "labels": {
          "beta.kubernetes.io/arch": "amd64",
          "beta.kubernetes.io/os": "linux",
          "kubernetes.io/arch": "amd64",
          "kubernetes.io/hostname": "cka-kodekloud-00",
          "kubernetes.io/os": "linux",
          "minikube.k8s.io/commit": "7a9f6a841470a207de8cf4bafcccee0969d8ba10",
          "minikube.k8s.io/name": "cka-kodekloud-00",
          "minikube.k8s.io/primary": "true",
          "minikube.k8s.io/updated_at": "2026_12_17T11_09_54_0700",
          "minikube.k8s.io/version": "v1.39.0",
          "node-role.kubernetes.io/control-plane": "",
          "node.kubernetes.io/exclude-from-external-load-balancers": ""
        },
        "name": "cka-kodekloud-00",
        "resourceVersion": "12266",
        "uid": "d1e8c244-037b-40fe-af52-e75ff74c9396"
      },
      "spec": {
        "podCIDR": "10.244.0.0/24",
        "podCIDRs": [
          "10.244.0.0/24"
        ]
      },
      "status": {
        "addresses": [
          {
            "address": "192.168.49.2",
            "type": "InternalIP"
          },
          {
            "address": "cka-kodekloud-00",
            "type": "Hostname"
          }
        ],
        "allocatable": {
          "cpu": "4",
          "ephemeral-storage": "107374182400",
          "hugepages-1Gi": "0",
          "hugepages-2Mi": "0",
          "memory": "15059704Ki",
          "pods": "110"
        },
        "capacity": {
          "cpu": "4",
          "ephemeral-storage": "107374182400",
          "hugepages-1Gi": "0",
          "hugepages-2Mi": "0",
          "memory": "15059704Ki",
          "pods": "110"
        },
        "conditions": [
          {
            "lastHeartbeatTime": "2026-12-17T08:37:35Z",
            "lastTransitionTime": "2026-12-17T05:39:44Z",
            "message": "kubelet has sufficient memory available",
            "reason": "KubeletHasSufficientMemory",
            "status": "False",
            "type": "MemoryPressure"
          },
          {
            "lastHeartbeatTime": "2026-12-17T08:37:35Z",
            "lastTransitionTime": "2026-12-17T05:39:44Z",
            "message": "kubelet has no disk pressure",
            "reason": "KubeletHasNoDiskPressure",
            "status": "False",
            "type": "DiskPressure"
          },
          {
            "lastHeartbeatTime": "2026-12-17T08:37:35Z",
            "lastTransitionTime": "2026-12-17T05:39:44Z",
            "message": "kubelet has sufficient PID available",
            "reason": "KubeletHasSufficientPID",
            "status": "False",
            "type": "PIDPressure"
          },
          {
            "lastHeartbeatTime": "2026-12-17T08:37:35Z",
            "lastTransitionTime": "2026-12-17T05:40:37Z",
            "message": "kubelet is posting ready status",
            "reason": "KubeletReady",
            "status": "True",
            "type": "Ready"
          }
        ],
        "daemonEndpoints": {
          "kubeletEndpoint": {
            "Port": 10250
          }
        },
        "declaredFeatures": [
          "ExtendWebSocketsToKubelet",
          "InPlacePodLevelResourcesVerticalScaling",
          "InPlacePodVerticalScalingInitContainers",
          "RestartAllContainersOnContainerExits"
        ],
        "features": {
          "supplementalGroupsPolicy": true
        },
        "images": [
          {
            "names": [
              "docker.io/kindest/kindnetd@sha256:07a4b3fe0077a0ae606cc0a200fc25a28fa64dcc30b8d311b461089969449f9a",
              "docker.io/kindest/kindnetd:v20250512-df8de77b"
            ],
            "sizeBytes": 44375501
          },
          {
            "names": [
              "docker.io/kindest/kindnetd@sha256:526969f0a1a7a788a7a96f53a4ad3b51607bde7bb2841edf52a02916e8d52650",
              "docker.io/kindest/kindnetd:v20260820-69b56db7"
            ],
            "sizeBytes": 39744255
          },
          {
            "names": [
              "registry.k8s.io/kube-apiserver@sha256:d1045e5c6d2f016797d22143eba7502e1bb712a4681836a7c35763a9c192dd70",
              "registry.k8s.io/kube-apiserver:v1.37.0"
            ],
            "sizeBytes": 31171933
          },
          {
            "names": [
              "registry.k8s.io/kube-proxy@sha256:77bf2b08ff8ac1a4a446cffaa85e79e87379c8cb54fcf60f2cb6c62c966829c8",
              "registry.k8s.io/kube-proxy:v1.37.0"
            ],
            "sizeBytes": 30200433
          },
          {
            "names": [
              "registry.k8s.io/kube-controller-manager@sha256:997c997924eb8574f63f204a0b0af133aaf33c10df84009c32d34037f4e0e077",
              "registry.k8s.io/kube-controller-manager:v1.37.0"
            ],
            "sizeBytes": 27291057
          },
          {
            "names": [
              "registry.k8s.io/coredns/coredns@sha256:900f9c109f7a33545d3c811516e8376df9019147b750f5ce3e254468769176ea",
              "registry.k8s.io/coredns/coredns:v1.14.6"
            ],
            "sizeBytes": 23758055
          },
          {
            "names": [
              "registry.k8s.io/etcd@sha256:6ecefbe2510c4a30573a62a4d6dd175acf881ca67003fcd91849a16df7a724d5",
              "registry.k8s.io/etcd:3.7.0-0"
            ],
            "sizeBytes": 22342384
          },
          {
            "names": [
              "registry.k8s.io/kube-scheduler@sha256:a27622f132aa09cf2461ba077894a070c0186ec607366d14e805912d4804d11f",
              "registry.k8s.io/kube-scheduler:v1.37.0"
            ],
            "sizeBytes": 20845306
          },
          {
            "names": [
              "gcr.io/k8s-minikube/storage-provisioner@sha256:18eb69d1418e854ad5a19e399310e52808a8321e4c441c1dddad8977a0d7a944",
              "gcr.io/k8s-minikube/storage-provisioner:v5"
            ],
            "sizeBytes": 9058936
          },
          {
            "names": [
              "docker.io/library/nginx@sha256:16e1ee2677b0d3bd86f318c5d92e53e77fd84ee60a51313f712b805367059865",
              "docker.io/library/nginx:1.31.11-alpine3.24-slim"
            ],
            "sizeBytes": 8301156
          },
          {
            "names": [
              "registry.k8s.io/pause@sha256:f548e0e8e3dc1896ca956272154dde3314e8cc4fde0a57577ee9fa1c63f5baf4",
              "registry.k8s.io/pause:3.10.2"
            ],
            "sizeBytes": 320805
          }
        ],
        "nodeInfo": {
          "architecture": "amd64",
          "bootID": "56ccee83-73e4-40c4-94bf-937e9520e5cd",
          "containerRuntimeVersion": "containerd://2.3.4",
          "kernelVersion": "7.2.11-300.fc45.x86_64",
          "kubeProxyVersion": "",
          "kubeletVersion": "v1.37.0",
          "machineID": "b7566eefbea02b7ce85821e86a97158b",
          "operatingSystem": "linux",
          "osImage": "Debian GNU/Linux 12 (bookworm)",
          "runningInUserNamespace": false,
          "swap": {
            "capacity": 40802181120
          },
          "systemUUID": "5212909a-f537-45be-95cf-aa8eac7eafac"
        },
        "runtimeHandlers": [
          {
            "features": {
              "recursiveReadOnlyMounts": true,
              "userNamespaces": true
            },
            "name": ""
          },
          {
            "features": {
              "recursiveReadOnlyMounts": true,
              "userNamespaces": true
            },
            "name": "runc"
          }
        ]
      }
    },
    {
      "apiVersion": "v1",
      "kind": "Node",
      "metadata": {
        "annotations": {
          "node.alpha.kubernetes.io/ttl": "0",
          "volumes.kubernetes.io/controller-managed-attach-detach": "true"
        },
        "creationTimestamp": "2026-12-17T05:40:34Z",
        "labels": {
          "beta.kubernetes.io/arch": "amd64",
          "beta.kubernetes.io/os": "linux",
          "kubernetes.io/arch": "amd64",
          "kubernetes.io/hostname": "cka-kodekloud-00-m02",
          "kubernetes.io/os": "linux",
          "minikube.k8s.io/commit": "7a9f6a841470a207de8cf4bafcccee0969d8ba10",
          "minikube.k8s.io/name": "cka-kodekloud-00",
          "minikube.k8s.io/primary": "false",
          "minikube.k8s.io/updated_at": "2026_12_17T11_10_34_0700",
          "minikube.k8s.io/version": "v1.39.0"
        },
        "name": "cka-kodekloud-00-m02",
        "resourceVersion": "11964",
        "uid": "5306e46f-a471-4145-97fa-7cf83dc0cfc6"
      },
      "spec": {
        "podCIDR": "10.244.1.0/24",
        "podCIDRs": [
          "10.244.1.0/24"
        ]
      },
      "status": {
        "addresses": [
          {
            "address": "192.168.49.3",
            "type": "InternalIP"
          },
          {
            "address": "cka-kodekloud-00-m02",
            "type": "Hostname"
          }
        ],
        "allocatable": {
          "cpu": "4",
          "ephemeral-storage": "107374182400",
          "hugepages-1Gi": "0",
          "hugepages-2Mi": "0",
          "memory": "15059704Ki",
          "pods": "110"
        },
        "capacity": {
          "cpu": "4",
          "ephemeral-storage": "107374182400",
          "hugepages-1Gi": "0",
          "hugepages-2Mi": "0",
          "memory": "15059704Ki",
          "pods": "110"
        },
        "conditions": [
          {
            "lastHeartbeatTime": "2026-12-17T08:32:59Z",
            "lastTransitionTime": "2026-12-17T05:40:34Z",
            "message": "kubelet has sufficient memory available",
            "reason": "KubeletHasSufficientMemory",
            "status": "False",
            "type": "MemoryPressure"
          },
          {
            "lastHeartbeatTime": "2026-12-17T08:32:59Z",
            "lastTransitionTime": "2026-12-17T05:40:34Z",
            "message": "kubelet has no disk pressure",
            "reason": "KubeletHasNoDiskPressure",
            "status": "False",
            "type": "DiskPressure"
          },
          {
            "lastHeartbeatTime": "2026-12-17T08:32:59Z",
            "lastTransitionTime": "2026-12-17T05:40:34Z",
            "message": "kubelet has sufficient PID available",
            "reason": "KubeletHasSufficientPID",
            "status": "False",
            "type": "PIDPressure"
          },
          {
            "lastHeartbeatTime": "2026-12-17T08:32:59Z",
            "lastTransitionTime": "2026-12-17T05:41:05Z",
            "message": "kubelet is posting ready status",
            "reason": "KubeletReady",
            "status": "True",
            "type": "Ready"
          }
        ],
        "daemonEndpoints": {
          "kubeletEndpoint": {
            "Port": 10250
          }
        },
        "declaredFeatures": [
          "ExtendWebSocketsToKubelet",
          "InPlacePodLevelResourcesVerticalScaling",
          "InPlacePodVerticalScalingInitContainers",
          "RestartAllContainersOnContainerExits"
        ],
        "features": {
          "supplementalGroupsPolicy": true
        },
        "images": [
          {
            "names": [
              "docker.io/kindest/kindnetd@sha256:07a4b3fe0077a0ae606cc0a200fc25a28fa64dcc30b8d311b461089969449f9a",
              "docker.io/kindest/kindnetd:v20250512-df8de77b"
            ],
            "sizeBytes": 44375501
          },
          {
            "names": [
              "docker.io/kindest/kindnetd@sha256:526969f0a1a7a788a7a96f53a4ad3b51607bde7bb2841edf52a02916e8d52650",
              "docker.io/kindest/kindnetd:v20260820-69b56db7"
            ],
            "sizeBytes": 39744255
          },
          {
            "names": [
              "registry.k8s.io/kube-apiserver@sha256:d1045e5c6d2f016797d22143eba7502e1bb712a4681836a7c35763a9c192dd70",
              "registry.k8s.io/kube-apiserver:v1.37.0"
            ],
            "sizeBytes": 31171933
          },
          {
            "names": [
              "registry.k8s.io/kube-proxy@sha256:77bf2b08ff8ac1a4a446cffaa85e79e87379c8cb54fcf60f2cb6c62c966829c8",
              "registry.k8s.io/kube-proxy:v1.37.0"
            ],
            "sizeBytes": 30200433
          },
          {
            "names": [
              "registry.k8s.io/kube-controller-manager@sha256:997c997924eb8574f63f204a0b0af133aaf33c10df84009c32d34037f4e0e077",
              "registry.k8s.io/kube-controller-manager:v1.37.0"
            ],
            "sizeBytes": 27291057
          },
          {
            "names": [
              "registry.k8s.io/coredns/coredns@sha256:900f9c109f7a33545d3c811516e8376df9019147b750f5ce3e254468769176ea",
              "registry.k8s.io/coredns/coredns:v1.14.6"
            ],
            "sizeBytes": 23758055
          },
          {
            "names": [
              "registry.k8s.io/etcd@sha256:6ecefbe2510c4a30573a62a4d6dd175acf881ca67003fcd91849a16df7a724d5",
              "registry.k8s.io/etcd:3.7.0-0"
            ],
            "sizeBytes": 22342384
          },
          {
            "names": [
              "registry.k8s.io/kube-scheduler@sha256:a27622f132aa09cf2461ba077894a070c0186ec607366d14e805912d4804d11f",
              "registry.k8s.io/kube-scheduler:v1.37.0"
            ],
            "sizeBytes": 20845306
          },
          {
            "names": [
              "gcr.io/k8s-minikube/storage-provisioner@sha256:18eb69d1418e854ad5a19e399310e52808a8321e4c441c1dddad8977a0d7a944",
              "gcr.io/k8s-minikube/storage-provisioner:v5"
            ],
            "sizeBytes": 9058936
          },
          {
            "names": [
              "docker.io/library/nginx@sha256:16e1ee2677b0d3bd86f318c5d92e53e77fd84ee60a51313f712b805367059865",
              "docker.io/library/nginx:1.31.11-alpine3.24-slim"
            ],
            "sizeBytes": 8301156
          },
          {
            "names": [
              "registry.k8s.io/pause@sha256:f548e0e8e3dc1896ca956272154dde3314e8cc4fde0a57577ee9fa1c63f5baf4",
              "registry.k8s.io/pause:3.10.2"
            ],
            "sizeBytes": 320805
          }
        ],
        "nodeInfo": {
          "architecture": "amd64",
          "bootID": "56ccee83-73e4-40c4-94bf-937e9520e5cd",
          "containerRuntimeVersion": "containerd://2.3.4",
          "kernelVersion": "7.2.11-300.fc45.x86_64",
          "kubeProxyVersion": "",
          "kubeletVersion": "v1.37.0",
          "machineID": "b7566eefbea02b7ce85821e86a97158b",
          "operatingSystem": "linux",
          "osImage": "Debian GNU/Linux 12 (bookworm)",
          "runningInUserNamespace": false,
          "swap": {
            "capacity": 40802181120
          },
          "systemUUID": "c33ed923-f4f8-4f33-96e1-433b43dda314"
        },
        "runtimeHandlers": [
          {
            "features": {
              "recursiveReadOnlyMounts": true,
              "userNamespaces": true
            },
            "name": ""
          },
          {
            "features": {
              "recursiveReadOnlyMounts": true,
              "userNamespaces": true
            },
            "name": "runc"
          }
        ]
      }
    },
    {
      "apiVersion": "v1",
      "kind": "Node",
      "metadata": {
        "annotations": {
          "node.alpha.kubernetes.io/ttl": "0",
          "volumes.kubernetes.io/controller-managed-attach-detach": "true"
        },
        "creationTimestamp": "2026-12-17T05:41:14Z",
        "labels": {
          "beta.kubernetes.io/arch": "amd64",
          "beta.kubernetes.io/os": "linux",
          "kubernetes.io/arch": "amd64",
          "kubernetes.io/hostname": "cka-kodekloud-00-m03",
          "kubernetes.io/os": "linux",
          "minikube.k8s.io/commit": "7a9f6a841470a207de8cf4bafcccee0969d8ba10",
          "minikube.k8s.io/name": "cka-kodekloud-00",
          "minikube.k8s.io/primary": "false",
          "minikube.k8s.io/updated_at": "2026_12_17T11_11_14_0700",
          "minikube.k8s.io/version": "v1.39.0"
        },
        "name": "cka-kodekloud-00-m03",
        "resourceVersion": "11962",
        "uid": "9a42d78f-2be9-4dd0-9f53-3aa4aff229af"
      },
      "spec": {
        "podCIDR": "10.244.2.0/24",
        "podCIDRs": [
          "10.244.2.0/24"
        ]
      },
      "status": {
        "addresses": [
          {
            "address": "192.168.49.4",
            "type": "InternalIP"
          },
          {
            "address": "cka-kodekloud-00-m03",
            "type": "Hostname"
          }
        ],
        "allocatable": {
          "cpu": "4",
          "ephemeral-storage": "107374182400",
          "hugepages-1Gi": "0",
          "hugepages-2Mi": "0",
          "memory": "15059704Ki",
          "pods": "110"
        },
        "capacity": {
          "cpu": "4",
          "ephemeral-storage": "107374182400",
          "hugepages-1Gi": "0",
          "hugepages-2Mi": "0",
          "memory": "15059704Ki",
          "pods": "110"
        },
        "conditions": [
          {
            "lastHeartbeatTime": "2026-12-17T08:32:57Z",
            "lastTransitionTime": "2026-12-17T05:41:14Z",
            "message": "kubelet has sufficient memory available",
            "reason": "KubeletHasSufficientMemory",
            "status": "False",
            "type": "MemoryPressure"
          },
          {
            "lastHeartbeatTime": "2026-12-17T08:32:57Z",
            "lastTransitionTime": "2026-12-17T05:41:14Z",
            "message": "kubelet has no disk pressure",
            "reason": "KubeletHasNoDiskPressure",
            "status": "False",
            "type": "DiskPressure"
          },
          {
            "lastHeartbeatTime": "2026-12-17T08:32:57Z",
            "lastTransitionTime": "2026-12-17T05:41:14Z",
            "message": "kubelet has sufficient PID available",
            "reason": "KubeletHasSufficientPID",
            "status": "False",
            "type": "PIDPressure"
          },
          {
            "lastHeartbeatTime": "2026-12-17T08:32:57Z",
            "lastTransitionTime": "2026-12-17T05:41:39Z",
            "message": "kubelet is posting ready status",
            "reason": "KubeletReady",
            "status": "True",
            "type": "Ready"
          }
        ],
        "daemonEndpoints": {
          "kubeletEndpoint": {
            "Port": 10250
          }
        },
        "declaredFeatures": [
          "ExtendWebSocketsToKubelet",
          "InPlacePodLevelResourcesVerticalScaling",
          "InPlacePodVerticalScalingInitContainers",
          "RestartAllContainersOnContainerExits"
        ],
        "features": {
          "supplementalGroupsPolicy": true
        },
        "images": [
          {
            "names": [
              "docker.io/kindest/kindnetd@sha256:07a4b3fe0077a0ae606cc0a200fc25a28fa64dcc30b8d311b461089969449f9a",
              "docker.io/kindest/kindnetd:v20250512-df8de77b"
            ],
            "sizeBytes": 44375501
          },
          {
            "names": [
              "docker.io/kindest/kindnetd@sha256:526969f0a1a7a788a7a96f53a4ad3b51607bde7bb2841edf52a02916e8d52650",
              "docker.io/kindest/kindnetd:v20260820-69b56db7"
            ],
            "sizeBytes": 39744255
          },
          {
            "names": [
              "registry.k8s.io/kube-apiserver@sha256:d1045e5c6d2f016797d22143eba7502e1bb712a4681836a7c35763a9c192dd70",
              "registry.k8s.io/kube-apiserver:v1.37.0"
            ],
            "sizeBytes": 31171933
          },
          {
            "names": [
              "registry.k8s.io/kube-proxy@sha256:77bf2b08ff8ac1a4a446cffaa85e79e87379c8cb54fcf60f2cb6c62c966829c8",
              "registry.k8s.io/kube-proxy:v1.37.0"
            ],
            "sizeBytes": 30200433
          },
          {
            "names": [
              "registry.k8s.io/kube-controller-manager@sha256:997c997924eb8574f63f204a0b0af133aaf33c10df84009c32d34037f4e0e077",
              "registry.k8s.io/kube-controller-manager:v1.37.0"
            ],
            "sizeBytes": 27291057
          },
          {
            "names": [
              "registry.k8s.io/coredns/coredns@sha256:900f9c109f7a33545d3c811516e8376df9019147b750f5ce3e254468769176ea",
              "registry.k8s.io/coredns/coredns:v1.14.6"
            ],
            "sizeBytes": 23758055
          },
          {
            "names": [
              "registry.k8s.io/etcd@sha256:6ecefbe2510c4a30573a62a4d6dd175acf881ca67003fcd91849a16df7a724d5",
              "registry.k8s.io/etcd:3.7.0-0"
            ],
            "sizeBytes": 22342384
          },
          {
            "names": [
              "registry.k8s.io/kube-scheduler@sha256:a27622f132aa09cf2461ba077894a070c0186ec607366d14e805912d4804d11f",
              "registry.k8s.io/kube-scheduler:v1.37.0"
            ],
            "sizeBytes": 20845306
          },
          {
            "names": [
              "gcr.io/k8s-minikube/storage-provisioner@sha256:18eb69d1418e854ad5a19e399310e52808a8321e4c441c1dddad8977a0d7a944",
              "gcr.io/k8s-minikube/storage-provisioner:v5"
            ],
            "sizeBytes": 9058936
          },
          {
            "names": [
              "docker.io/library/nginx@sha256:16e1ee2677b0d3bd86f318c5d92e53e77fd84ee60a51313f712b805367059865",
              "docker.io/library/nginx:1.31.11-alpine3.24-slim"
            ],
            "sizeBytes": 8301156
          },
          {
            "names": [
              "registry.k8s.io/pause@sha256:f548e0e8e3dc1896ca956272154dde3314e8cc4fde0a57577ee9fa1c63f5baf4",
              "registry.k8s.io/pause:3.10.2"
            ],
            "sizeBytes": 320805
          }
        ],
        "nodeInfo": {
          "architecture": "amd64",
          "bootID": "56ccee83-73e4-40c4-94bf-937e9520e5cd",
          "containerRuntimeVersion": "containerd://2.3.4",
          "kernelVersion": "7.2.11-300.fc45.x86_64",
          "kubeProxyVersion": "",
          "kubeletVersion": "v1.37.0",
          "machineID": "b7566eefbea02b7ce85821e86a97158b",
          "operatingSystem": "linux",
          "osImage": "Debian GNU/Linux 12 (bookworm)",
          "runningInUserNamespace": false,
          "swap": {
            "capacity": 40802181120
          },
          "systemUUID": "69f4de1e-38a1-4cda-8078-7acb44c58d71"
        },
        "runtimeHandlers": [
          {
            "features": {
              "recursiveReadOnlyMounts": true,
              "userNamespaces": true
            },
            "name": ""
          },
          {
            "features": {
              "recursiveReadOnlyMounts": true,
              "userNamespaces": true
            },
            "name": "runc"
          }
        ]
      }
    }
  ],
  "kind": "List",
  "metadata": {
    "resourceVersion": ""
  }
}
```
