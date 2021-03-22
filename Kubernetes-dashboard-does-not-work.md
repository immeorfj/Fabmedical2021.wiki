# Complee Kubernetes dashboard actions using kubectl
If the Kubernetes dashboard does not work through bash commands instead.

## Exercise 3
### Task 2
Step 1-3
`$ nano api.service.yml`

Insert 
```
apiVersion: v1
kind: Service
metadata:
  labels:
    k8s-app: api
  name: api
spec:
  ports:
    - port: 3001
      protocol: TCP
      targetPort: 3001
  selector:
    k8s-app: api
```

`$ nano api.deployment.yml`

Insert with [LOGIN_SERVER] replaced
``` 
apiVersion: apps/v1
kind: Deployment
metadata:
  labels:
    k8s-app: api
  name: api
  namespace: default
spec:
  progressDeadlineSeconds: 600
  replicas: 1
  revisionHistoryLimit: 10
  selector:
    matchLabels:
      k8s-app: api
  strategy:
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
    type: RollingUpdate
  template:
    metadata:
      labels:
        k8s-app: api
      name: api
    spec:
      containers:
      - image: [LOGIN_SERVER]/content-api
        imagePullPolicy: Always
        name: api
        resources:
          requests:
            cpu: "1"
            memory: 125Mi
        securityContext:
          privileged: false
        terminationMessagePath: /dev/termination-log
        terminationMessagePolicy: File
      dnsPolicy: ClusterFirst
      restartPolicy: Always
      schedulerName: default-scheduler
      securityContext: {}
      terminationGracePeriodSeconds: 30
```

Step 4
`$ kubectl create --save-config=true -f api.deployment.yml -f api.service.yml`
deployment.apps/api created
service/api created

Step 5
`$ kubectl get pods`
```
NAME                   READY   STATUS             RESTARTS   AGE
api-55dfdc9695-kpf2z   0/1     CrashLoopBackOff   19         84m
```

`$ kubectl logs api-55dfdc9695-kpf2z`
```
> content-api@0.0.0 start
> node ./server.js

Listening on port 3001
Could not connect to MongoDB!
MongooseServerSelectionError: connect ECONNREFUSED 127.0.0.1:27017
```

Step 13
Open nano
`$ nano cosmos-secret.yml`

Copy the content into the file and save it.

Apply secret til AKS cluster
`$ kubectl apply -f cosmos-secret.yml`
secret/cosmosdb created

Step 17-19
`$ kubectl edit deployment api`

Press Insert
Navigate using the arrow keys and insert the env section, as specified.
Make sure to get correct identation. Remove spaces to align with the screenshot in the lab guidance.
Press Ctrl + C and write :wq and press Enter.

If the result is not as show below, then something is wrong with the formatting:
deployment.apps/api edited

Step 20
Run below commnad and validate that READY is now 1/1 and STATUS is Running
`$ kubectl get pods`
```
NAME                   READY   STATUS    RESTARTS   AGE
api-56ffdf7ccf-hqfs6   1/1     Running   0          5m4s
```

### Task 3 
Step 11-13
`$ kubectl get services`
```
NAME         TYPE           CLUSTER-IP     EXTERNAL-IP    PORT(S)        AGE
api          ClusterIP      10.0.25.22     <none>         3001/TCP       130m
kubernetes   ClusterIP      10.0.0.1       <none>         443/TCP        5h21m
web          LoadBalancer   10.0.105.201   52.170.0.118   80:32715/TCP   2m43s
```

If it says <pending> wait 10 seconds and run the command again.
Open a browser tab and enter http://<EXTERNAL-IP of web>. E.g. http://52.170.0.118

### Task 4
Step 1-4
`$ kubectl delete deployment web`
deployment.apps "web" deleted
`$ kubectl delete service web`
service "web" deleted

Step 25
`$ kubectl get services`
```
NAME         TYPE           CLUSTER-IP    EXTERNAL-IP     PORT(S)        AGE
api          ClusterIP      10.0.25.22    <none>          3001/TCP       165m
kubernetes   ClusterIP      10.0.0.1      <none>          443/TCP        5h56m
web          LoadBalancer   10.0.30.182   52.170.79.138   80:30025/TCP   73s
```

If it says <pending> wait 10 seconds and run the command again.
Open a browser tab and enter http://<EXTERNAL-IP of web>. E.g. http://52.170.79.138


### Task 5
Step 1-4

## Exercise 4
### Task 1
Step 1-10
`$ kubectl scale deployment api --replicas=2`

See that the scaling has completed using 
`$ kubectl get pods`
```
NAME                   READY   STATUS    RESTARTS   AGE
api-56ffdf7ccf-fxf9p   0/1     Pending   0          3s
api-56ffdf7ccf-hqfs6   1/1     Running   0          134m
web-6c4d55bcc-7qmxz    1/1     Running   4          72m
```

If one of the pods appear to be stuck in  status Pending run the following command
`$ kubectl describe pod api-56ffdf7ccf-fxf9p`

From this you might see that there are insufficient CPU resources.

One way of correcting this is to down scale the CPU for the api deployment
`$ kubectl edit deployment api`
Find cpu and change 1 to 200m
Press Ctrl+C and write :wq to save the changes

`$ kubectl get pods`

You should now see that new pods are being created and it should now be possible to have 2 running api pods.


### Task 2
Step 1-7 except step 5, which describes what is to be changed.
`$ kubectl edit deployment api`

Step 8-10
`$ kubectl scale deployment api --replicas=4`
`$ kubectl get pods`
```
NAME                   READY   STATUS    RESTARTS   AGE
api-6586f65595-cp6kz   1/1     Running   0          6m21s
api-6586f65595-gqfjw   0/1     Pending   0          13s
api-6586f65595-pkgsn   0/1     Pending   0          13s
api-6586f65595-wjwd5   1/1     Running   0          6m25s
web-6c4d55bcc-7qmxz    1/1     Running   4          110m
```

There will be 2 Running and 2 Pending api pods. Copy NAME for a Pending pod and run below command with NAME replaced.
`$ kubectl describe pod NAME`

In the bottom yo ushould see a message like 
```
....
Events:
  Type     Reason            Age                  From               Message
  ----     ------            ----                 ----               -------
  Warning  FailedScheduling  84s (x2 over 2m29s)  default-scheduler  0/2 nodes are available: 2 node(s) didn't have free ports for the requestedpod ports.
```

See Step 11 for the explanation.

Step 12-13
`$ kubectl scale deployment api --replicas=2`
`$ kubectl get pods`
```
NAME                   READY   STATUS    RESTARTS   AGE
api-6586f65595-cp6kz   1/1     Running   0          11m
api-6586f65595-wjwd5   1/1     Running   0          12m
web-6c4d55bcc-7qmxz    1/1     Running   4          115m
```

### Task 3
Scaling is done using below command where <replicas> is replaced by the number of desired pods 
`$ kubectl scale deployment api --replicas=<replicas>`

Deletion of a pod, where NAME is replaced by the NAME of the pod 
`$ kubectl delete pod NAME`