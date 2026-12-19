#### Command
```bash
kubectl get all --output=yaml
```
#### Command output
```yml
apiVersion: v1
items:
- apiVersion: v1
  kind: Pod
  metadata:
    creationTimestamp: "2026-12-17T06:54:10Z"
    generateName: nginx-deployment-7c74c76d56-
    generation: 1
    labels:
      app: nginx-app
      pod-template-hash: 7c74c76d56
    name: nginx-deployment-7c74c76d56-29rp6
    namespace: default
    ownerReferences:
    - apiVersion: apps/v1
      blockOwnerDeletion: true
      controller: true
      kind: ReplicaSet
      name: nginx-deployment-7c74c76d56
      uid: 988487f8-c2bd-4f0c-aeab-d6e7832b1d95
    resourceVersion: "5431"
    uid: a58f3772-73c5-4ddb-9eea-72157de37a8e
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
        name: kube-api-access-wxvnb
        readOnly: true
    dnsPolicy: ClusterFirst
    enableServiceLinks: true
    nodeName: cka-kodekloud-00-m02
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
    - name: kube-api-access-wxvnb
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
      lastTransitionTime: "2026-12-17T06:54:11Z"
      observedGeneration: 1
      status: "True"
      type: PodReadyToStartContainers
    - lastProbeTime: null
      lastTransitionTime: "2026-12-17T06:54:10Z"
      observedGeneration: 1
      status: "True"
      type: Initialized
    - lastProbeTime: null
      lastTransitionTime: "2026-12-17T06:54:21Z"
      observedGeneration: 1
      status: "True"
      type: Ready
    - lastProbeTime: null
      lastTransitionTime: "2026-12-17T06:54:21Z"
      observedGeneration: 1
      status: "True"
      type: ContainersReady
    - lastProbeTime: null
      lastTransitionTime: "2026-12-17T06:54:10Z"
      observedGeneration: 1
      status: "True"
      type: PodScheduled
    containerStatuses:
    - containerID: containerd://9833e799a49c245c3a2c38fb4a5a92ae37d04100fe97c152dd19eed489901c56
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
          startedAt: "2026-12-17T06:54:21Z"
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
        name: kube-api-access-wxvnb
        readOnly: true
        recursiveReadOnly: Disabled
    hostIP: 192.168.49.3
    hostIPs:
    - ip: 192.168.49.3
    observedGeneration: 1
    phase: Running
    podIP: 10.244.1.2
    podIPs:
    - ip: 10.244.1.2
    qosClass: BestEffort
    resources: {}
    startTime: "2026-12-17T06:54:10Z"
- apiVersion: v1
  kind: Pod
  metadata:
    creationTimestamp: "2026-12-17T06:54:10Z"
    generateName: nginx-deployment-7c74c76d56-
    generation: 1
    labels:
      app: nginx-app
      pod-template-hash: 7c74c76d56
    name: nginx-deployment-7c74c76d56-5vwg6
    namespace: default
    ownerReferences:
    - apiVersion: apps/v1
      blockOwnerDeletion: true
      controller: true
      kind: ReplicaSet
      name: nginx-deployment-7c74c76d56
      uid: 988487f8-c2bd-4f0c-aeab-d6e7832b1d95
    resourceVersion: "5426"
    uid: 6f44f104-8e3d-4100-aefb-09170ad531ca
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
        name: kube-api-access-594tq
        readOnly: true
    dnsPolicy: ClusterFirst
    enableServiceLinks: true
    nodeName: cka-kodekloud-00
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
    - name: kube-api-access-594tq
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
      lastTransitionTime: "2026-12-17T06:54:11Z"
      observedGeneration: 1
      status: "True"
      type: PodReadyToStartContainers
    - lastProbeTime: null
      lastTransitionTime: "2026-12-17T06:54:10Z"
      observedGeneration: 1
      status: "True"
      type: Initialized
    - lastProbeTime: null
      lastTransitionTime: "2026-12-17T06:54:21Z"
      observedGeneration: 1
      status: "True"
      type: Ready
    - lastProbeTime: null
      lastTransitionTime: "2026-12-17T06:54:21Z"
      observedGeneration: 1
      status: "True"
      type: ContainersReady
    - lastProbeTime: null
      lastTransitionTime: "2026-12-17T06:54:10Z"
      observedGeneration: 1
      status: "True"
      type: PodScheduled
    containerStatuses:
    - containerID: containerd://f965910c9f81182ca71563caf678051a247b764345aa0c636ebcd2a453491315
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
          startedAt: "2026-12-17T06:54:21Z"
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
        name: kube-api-access-594tq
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
    startTime: "2026-12-17T06:54:10Z"
- apiVersion: v1
  kind: Pod
  metadata:
    creationTimestamp: "2026-12-17T06:54:10Z"
    generateName: nginx-deployment-7c74c76d56-
    generation: 1
    labels:
      app: nginx-app
      pod-template-hash: 7c74c76d56
    name: nginx-deployment-7c74c76d56-hrnqn
    namespace: default
    ownerReferences:
    - apiVersion: apps/v1
      blockOwnerDeletion: true
      controller: true
      kind: ReplicaSet
      name: nginx-deployment-7c74c76d56
      uid: 988487f8-c2bd-4f0c-aeab-d6e7832b1d95
    resourceVersion: "5445"
    uid: 389e150c-7d66-4a46-a005-0b2829f4cd46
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
        name: kube-api-access-r8m74
        readOnly: true
    dnsPolicy: ClusterFirst
    enableServiceLinks: true
    nodeName: cka-kodekloud-00-m03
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
    - name: kube-api-access-r8m74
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
      lastTransitionTime: "2026-12-17T06:54:11Z"
      observedGeneration: 1
      status: "True"
      type: PodReadyToStartContainers
    - lastProbeTime: null
      lastTransitionTime: "2026-12-17T06:54:10Z"
      observedGeneration: 1
      status: "True"
      type: Initialized
    - lastProbeTime: null
      lastTransitionTime: "2026-12-17T06:54:24Z"
      observedGeneration: 1
      status: "True"
      type: Ready
    - lastProbeTime: null
      lastTransitionTime: "2026-12-17T06:54:24Z"
      observedGeneration: 1
      status: "True"
      type: ContainersReady
    - lastProbeTime: null
      lastTransitionTime: "2026-12-17T06:54:10Z"
      observedGeneration: 1
      status: "True"
      type: PodScheduled
    containerStatuses:
    - containerID: containerd://ce1357829a464e64dd711a8c06cefcde44207ab4382ba93b62f6f33d0a9c49ce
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
          startedAt: "2026-12-17T06:54:24Z"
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
        name: kube-api-access-r8m74
        readOnly: true
        recursiveReadOnly: Disabled
    hostIP: 192.168.49.4
    hostIPs:
    - ip: 192.168.49.4
    observedGeneration: 1
    phase: Running
    podIP: 10.244.2.3
    podIPs:
    - ip: 10.244.2.3
    qosClass: BestEffort
    resources: {}
    startTime: "2026-12-17T06:54:10Z"
- apiVersion: v1
  kind: Pod
  metadata:
    creationTimestamp: "2026-12-17T06:54:10Z"
    generateName: nginx-deployment-7c74c76d56-
    generation: 1
    labels:
      app: nginx-app
      pod-template-hash: 7c74c76d56
    name: nginx-deployment-7c74c76d56-tr5qf
    namespace: default
    ownerReferences:
    - apiVersion: apps/v1
      blockOwnerDeletion: true
      controller: true
      kind: ReplicaSet
      name: nginx-deployment-7c74c76d56
      uid: 988487f8-c2bd-4f0c-aeab-d6e7832b1d95
    resourceVersion: "5438"
    uid: e9b122d4-57cc-4a78-acdd-84cd44c04492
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
        name: kube-api-access-qxzcz
        readOnly: true
    dnsPolicy: ClusterFirst
    enableServiceLinks: true
    nodeName: cka-kodekloud-00-m03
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
    - name: kube-api-access-qxzcz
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
      lastTransitionTime: "2026-12-17T06:54:10Z"
      observedGeneration: 1
      status: "True"
      type: PodReadyToStartContainers
    - lastProbeTime: null
      lastTransitionTime: "2026-12-17T06:54:10Z"
      observedGeneration: 1
      status: "True"
      type: Initialized
    - lastProbeTime: null
      lastTransitionTime: "2026-12-17T06:54:22Z"
      observedGeneration: 1
      status: "True"
      type: Ready
    - lastProbeTime: null
      lastTransitionTime: "2026-12-17T06:54:22Z"
      observedGeneration: 1
      status: "True"
      type: ContainersReady
    - lastProbeTime: null
      lastTransitionTime: "2026-12-17T06:54:10Z"
      observedGeneration: 1
      status: "True"
      type: PodScheduled
    containerStatuses:
    - containerID: containerd://5853aeef149e76c3cb92ea4c7aed4ded5435bfbfcd3791b4d4ab0494e5d0a3a3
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
          startedAt: "2026-12-17T06:54:22Z"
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
        name: kube-api-access-qxzcz
        readOnly: true
        recursiveReadOnly: Disabled
    hostIP: 192.168.49.4
    hostIPs:
    - ip: 192.168.49.4
    observedGeneration: 1
    phase: Running
    podIP: 10.244.2.2
    podIPs:
    - ip: 10.244.2.2
    qosClass: BestEffort
    resources: {}
    startTime: "2026-12-17T06:54:10Z"
- apiVersion: v1
  kind: Service
  metadata:
    creationTimestamp: "2026-12-17T05:39:52Z"
    labels:
      component: apiserver
      provider: kubernetes
    name: kubernetes
    namespace: default
    resourceVersion: "257"
    uid: 29475ada-60ca-4d17-bfbe-1c5170e57fe7
  spec:
    clusterIP: 10.96.0.1
    clusterIPs:
    - 10.96.0.1
    internalTrafficPolicy: Cluster
    ipFamilies:
    - IPv4
    ipFamilyPolicy: SingleStack
    ports:
    - name: https
      port: 443
      protocol: TCP
      targetPort: 8443
    sessionAffinity: None
    type: ClusterIP
  status:
    loadBalancer: {}
- apiVersion: apps/v1
  kind: Deployment
  metadata:
    annotations:
      deployment.kubernetes.io/revision: "1"
    creationTimestamp: "2026-12-17T06:54:10Z"
    generation: 1
    labels:
      app: nginx-app
    name: nginx-deployment
    namespace: default
    resourceVersion: "5447"
    uid: c5af0dba-96fc-4c22-be33-75196744936b
  spec:
    progressDeadlineSeconds: 600
    replicas: 4
    revisionHistoryLimit: 10
    selector:
      matchLabels:
        app: nginx-app
    strategy:
      rollingUpdate:
        maxSurge: 25%
        maxUnavailable: 25%
      type: RollingUpdate
    template:
      metadata:
        labels:
          app: nginx-app
        name: nginx-pod
        namespace: default
      spec:
        containers:
        - image: docker.io/library/nginx:1.31.11-alpine3.24-slim
          imagePullPolicy: IfNotPresent
          name: nginx-container
          resources: {}
          terminationMessagePath: /dev/termination-log
          terminationMessagePolicy: File
        dnsPolicy: ClusterFirst
        restartPolicy: Always
        schedulerName: default-scheduler
        securityContext: {}
        terminationGracePeriodSeconds: 30
  status:
    availableReplicas: 4
    conditions:
    - lastTransitionTime: "2026-12-17T06:54:22Z"
      lastUpdateTime: "2026-12-17T06:54:22Z"
      message: Deployment has minimum availability.
      reason: MinimumReplicasAvailable
      status: "True"
      type: Available
    - lastTransitionTime: "2026-12-17T06:54:10Z"
      lastUpdateTime: "2026-12-17T06:54:24Z"
      message: ReplicaSet "nginx-deployment-7c74c76d56" has successfully progressed.
      reason: NewReplicaSetAvailable
      status: "True"
      type: Progressing
    observedGeneration: 1
    readyReplicas: 4
    replicas: 4
    terminatingReplicas: 0
    updatedReplicas: 4
- apiVersion: apps/v1
  kind: ReplicaSet
  metadata:
    annotations:
      deployment.kubernetes.io/desired-replicas: "4"
      deployment.kubernetes.io/max-replicas: "5"
      deployment.kubernetes.io/revision: "1"
    creationTimestamp: "2026-12-17T06:54:10Z"
    generation: 1
    labels:
      app: nginx-app
      pod-template-hash: 7c74c76d56
    name: nginx-deployment-7c74c76d56
    namespace: default
    ownerReferences:
    - apiVersion: apps/v1
      blockOwnerDeletion: true
      controller: true
      kind: Deployment
      name: nginx-deployment
      uid: c5af0dba-96fc-4c22-be33-75196744936b
    resourceVersion: "5446"
    uid: 988487f8-c2bd-4f0c-aeab-d6e7832b1d95
  spec:
    replicas: 4
    selector:
      matchLabels:
        app: nginx-app
        pod-template-hash: 7c74c76d56
    template:
      metadata:
        labels:
          app: nginx-app
          pod-template-hash: 7c74c76d56
        name: nginx-pod
        namespace: default
      spec:
        containers:
        - image: docker.io/library/nginx:1.31.11-alpine3.24-slim
          imagePullPolicy: IfNotPresent
          name: nginx-container
          resources: {}
          terminationMessagePath: /dev/termination-log
          terminationMessagePolicy: File
        dnsPolicy: ClusterFirst
        restartPolicy: Always
        schedulerName: default-scheduler
        securityContext: {}
        terminationGracePeriodSeconds: 30
  status:
    availableReplicas: 4
    fullyLabeledReplicas: 4
    observedGeneration: 1
    readyReplicas: 4
    replicas: 4
    terminatingReplicas: 0
kind: List
metadata:
  resourceVersion: ""
```
