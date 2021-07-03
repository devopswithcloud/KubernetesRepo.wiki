## Imperative Commands - Pods 
```bash
kubectl run nginx --image nginx

# Attach a label to a pod
kubectl run nginx --image nginx --labels app=frontend,owner=siva

#Filter pods based on labels
kubectl get pods -l app=frontend

# Label an existing pod
kubectl label pod my-pod day=thursday billing=free

# Remove a label
 kubectl label pod my-pod day-

# Delete a pod based on labels
kubectl delete pod -l app=frontend,owner=siva

# Overwrite an existing label
kubectl label pod my-pod4 app=backend billing=myown --overwrite

# Describe the pods
kubectl describe pod <podname>

# Expose a pod
kubectl expose pod my-pod --port 80 --target-port 80 --type NodePort

# Port Forwarding to test in localhost
 sudo kubectl port-forward my-pod 8084:80

# Login to pod
kubectl exec -it podname -- /bin/bash

# Dry run pod
 kubectl run yamlpod --image nginx --dry-run=client -o yaml > yamlpo.yaml 

# Explain Pod
kubectl explain pods

# Gives Verbose logging
kubectl get pods --v 6
kubectl get pods -o wide --sort-by .spec.nodeName

# Kubectl cheatsheet
https://kubernetes.io/docs/reference/kubectl/cheatsheet/

```

### Pods with yaml
```yaml
# First Pod Example
apiVersion: v1
kind: Pod
metadata: 
  name: my-pod
  labels: 
    app: frontend
spec:
  containers:
  - name: my-container
    image: nginx
```

### Replication Controller
```yaml
apiVersion: v1
kind: ReplicationController
metadata:
  name: new-rc
spec:
  template:
    metadata:
      name: new-pod
      labels:
        env: test
        dc: mum
    spec:
      containers:
        - image: nginx
          name: nginximage
  replicas: 4
  selector: # This acts like an and operator
    env: test
    dc: mum
```

### Replication Set
```yaml
# kubectl run hydpod --image nginx -l env=dev,tier=frontend,dc=hyd
# kubectl run mumpod --image nginx -l env=dev,tier=frontend,dc=mum
# kubectl run chennaipod --image nginx -l env=dev,tier=frontend,dc=chen
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: frontend
spec:
  template:
    metadata:
      labels:
        tier: frontend
        env: dev
    spec:
      containers:
      - image: nginx
        name: frontend-image
  replicas: 3
  selector:
    matchLabels:
      env: dev
    matchExpressions:
    - { key: tier, operator: In, values: [frontend, rs]}
    - { key: dc, operator: NotIn, values: [mum, hyd]}

```

