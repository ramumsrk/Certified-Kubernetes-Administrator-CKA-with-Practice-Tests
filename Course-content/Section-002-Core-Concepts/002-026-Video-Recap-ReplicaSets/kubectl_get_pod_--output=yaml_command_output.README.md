#### Command
```bash
kubectl get pod --output=yaml
```
#### Command output
```yml
apiVersion: v1
items:
- apiVersion: v1
  kind: Pod
  metadata:
    creationTimestamp: "2026-12-16T17:47:39Z"
    generateName: nginx-replicationcontroller-
    generation: 1
    labels:
      app: nginx-app
    name: nginx-replicationcontroller-nwjt5
    namespace: default
    ownerReferences:
    - apiVersion: v1
      blockOwnerDeletion: true
      controller: true
      kind: ReplicationController
      name: nginx-replicationcontroller
      uid: 43480d5a-325a-46b5-9cca-03b07e94ac6a
    resourceVersion: "22687"
    uid: 1e51b6c6-76f7-4c2c-a954-f944c2f5420f
  spec:
    containers:
    - image: docker.io/library/nginx:1.31.11-alpine3.24-slim
      imagePullPolicy: IfNotPresent
      name: nginx-container
      resources: {}
      terminationMessagePath: /dev/termination-log
      terminationMessagePolicy: File
      volumeMounts:
      - mountPath: /var/run/secrets/kubernetes.io/serviceaccount
        name: kube-api-access-x5j98
        readOnly: true
    dnsPolicy: ClusterFirst
    enableServiceLinks: true
    nodeName: cka-kodekloud-m02
    preemptionPolicy: PreemptLowerPriority
    priority: 0
    restartPolicy: Always
    schedulerName: default-scheduler
    securityContext: {}
    serviceAccount: default
    serviceAccountName: default
    terminationGracePeriodSeconds: 30
    tolerations:
    - effect: NoExecute
      key: node.kubernetes.io/not-ready
      operator: Exists
      tolerationSeconds: 300
    - effect: NoExecute
      key: node.kubernetes.io/unreachable
      operator: Exists
      tolerationSeconds: 300
    volumes:
    - name: kube-api-access-x5j98
      projected:
        defaultMode: 420
        sources:
        - serviceAccountToken:
            expirationSeconds: 3607
            path: token
        - configMap:
            items:
            - key: ca.crt
              path: ca.crt
            name: kube-root-ca.crt
        - downwardAPI:
            items:
            - fieldRef:
                apiVersion: v1
                fieldPath: metadata.namespace
              path: namespace
  status:
    conditions:
    - lastProbeTime: null
      lastTransitionTime: "2026-12-16T17:47:40Z"
      observedGeneration: 1
      status: "True"
      type: PodReadyToStartContainers
    - lastProbeTime: null
      lastTransitionTime: "2026-12-16T17:47:39Z"
      observedGeneration: 1
      status: "True"
      type: Initialized
    - lastProbeTime: null
      lastTransitionTime: "2026-12-16T17:47:41Z"
      observedGeneration: 1
      status: "True"
      type: Ready
    - lastProbeTime: null
      lastTransitionTime: "2026-12-16T17:47:41Z"
      observedGeneration: 1
      status: "True"
      type: ContainersReady
    - lastProbeTime: null
      lastTransitionTime: "2026-12-16T17:47:39Z"
      observedGeneration: 1
      status: "True"
      type: PodScheduled
    containerStatuses:
    - containerID: containerd://a4e062d02938c7cffc461bf814a786b21f4223d07b3d9aa769d1944a4d482d06
      image: docker.io/library/nginx:1.31.11-alpine3.24-slim
      imageID: docker.io/library/nginx@sha256:16e1ee2677b0d3bd86f318c5d92e53e77fd84ee60a51313f712b805367059865
      lastState: {}
      name: nginx-container
      ready: true
      resources: {}
      restartCount: 0
      started: true
      state:
        running:
          startedAt: "2026-12-16T17:47:41Z"
      user:
        linux:
          gid: 0
          supplementalGroups:
          - 0
          - 1
          - 2
          - 3
          - 4
          - 6
          - 10
          - 11
          - 20
          - 26
          - 27
          uid: 0
      volumeMounts:
      - mountPath: /var/run/secrets/kubernetes.io/serviceaccount
        name: kube-api-access-x5j98
        readOnly: true
        recursiveReadOnly: Disabled
    hostIP: 192.168.49.3
    hostIPs:
    - ip: 192.168.49.3
    observedGeneration: 1
    phase: Running
    podIP: 10.244.1.3
    podIPs:
    - ip: 10.244.1.3
    qosClass: BestEffort
    resources: {}
    startTime: "2026-12-16T17:47:39Z"
- apiVersion: v1
  kind: Pod
  metadata:
    creationTimestamp: "2026-12-16T17:47:39Z"
    generateName: nginx-replicationcontroller-
    generation: 1
    labels:
      app: nginx-app
    name: nginx-replicationcontroller-tqz7r
    namespace: default
    ownerReferences:
    - apiVersion: v1
      blockOwnerDeletion: true
      controller: true
      kind: ReplicationController
      name: nginx-replicationcontroller
      uid: 43480d5a-325a-46b5-9cca-03b07e94ac6a
    resourceVersion: "22701"
    uid: a5da4287-ba53-4db4-8363-6866caf620e5
  spec:
    containers:
    - image: docker.io/library/nginx:1.31.11-alpine3.24-slim
      imagePullPolicy: IfNotPresent
      name: nginx-container
      resources: {}
      terminationMessagePath: /dev/termination-log
      terminationMessagePolicy: File
      volumeMounts:
      - mountPath: /var/run/secrets/kubernetes.io/serviceaccount
        name: kube-api-access-pwmlv
        readOnly: true
    dnsPolicy: ClusterFirst
    enableServiceLinks: true
    nodeName: cka-kodekloud
    preemptionPolicy: PreemptLowerPriority
    priority: 0
    restartPolicy: Always
    schedulerName: default-scheduler
    securityContext: {}
    serviceAccount: default
    serviceAccountName: default
    terminationGracePeriodSeconds: 30
    tolerations:
    - effect: NoExecute
      key: node.kubernetes.io/not-ready
      operator: Exists
      tolerationSeconds: 300
    - effect: NoExecute
      key: node.kubernetes.io/unreachable
      operator: Exists
      tolerationSeconds: 300
    volumes:
    - name: kube-api-access-pwmlv
      projected:
        defaultMode: 420
        sources:
        - serviceAccountToken:
            expirationSeconds: 3607
            path: token
        - configMap:
            items:
            - key: ca.crt
              path: ca.crt
            name: kube-root-ca.crt
        - downwardAPI:
            items:
            - fieldRef:
                apiVersion: v1
                fieldPath: metadata.namespace
              path: namespace
  status:
    conditions:
    - lastProbeTime: null
      lastTransitionTime: "2026-12-16T17:47:40Z"
      observedGeneration: 1
      status: "True"
      type: PodReadyToStartContainers
    - lastProbeTime: null
      lastTransitionTime: "2026-12-16T17:47:39Z"
      observedGeneration: 1
      status: "True"
      type: Initialized
    - lastProbeTime: null
      lastTransitionTime: "2026-12-16T17:47:48Z"
      observedGeneration: 1
      status: "True"
      type: Ready
    - lastProbeTime: null
      lastTransitionTime: "2026-12-16T17:47:48Z"
      observedGeneration: 1
      status: "True"
      type: ContainersReady
    - lastProbeTime: null
      lastTransitionTime: "2026-12-16T17:47:39Z"
      observedGeneration: 1
      status: "True"
      type: PodScheduled
    containerStatuses:
    - containerID: containerd://33e6de1b7ed46614af9fac9eb3602bc17bee9b917a2e0d352c253d86429060ae
      image: docker.io/library/nginx:1.31.11-alpine3.24-slim
      imageID: docker.io/library/nginx@sha256:16e1ee2677b0d3bd86f318c5d92e53e77fd84ee60a51313f712b805367059865
      lastState: {}
      name: nginx-container
      ready: true
      resources: {}
      restartCount: 0
      started: true
      state:
        running:
          startedAt: "2026-12-16T17:47:48Z"
      user:
        linux:
          gid: 0
          supplementalGroups:
          - 0
          - 1
          - 2
          - 3
          - 4
          - 6
          - 10
          - 11
          - 20
          - 26
          - 27
          uid: 0
      volumeMounts:
      - mountPath: /var/run/secrets/kubernetes.io/serviceaccount
        name: kube-api-access-pwmlv
        readOnly: true
        recursiveReadOnly: Disabled
    hostIP: 192.168.49.2
    hostIPs:
    - ip: 192.168.49.2
    observedGeneration: 1
    phase: Running
    podIP: 10.244.0.3
    podIPs:
    - ip: 10.244.0.3
    qosClass: BestEffort
    resources: {}
    startTime: "2026-12-16T17:47:39Z"
kind: List
metadata:
  resourceVersion: ""
```
