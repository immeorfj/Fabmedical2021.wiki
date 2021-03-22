# Gennemfør Kubernetes dashboard handlinger via kubectl
Hvis Kubernetes dashboard ikke fungerer kan handlinger udføres via bash kommandoer i stedet

## Exercise 3
### Task 2
Step 1-3
`$ nano api.service.yml`

Indsæt 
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

Indsæt med [LOGIN_SERVER] erstattet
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
Åbn nano
`$ nano cosmos-secret.yml`

Kopier indhold ind i filen og gem den

Apply secret til AKS cluster
`$ kubectl apply -f cosmos-secret.yml`
secret/cosmosdb created

Step 17-19
`$ kubectl edit deployment api`

Tryk Insert
Navigér med piletasterne og indsæt env sektionen, som angivet.
Sørg for at identation er korrekt. Tilføj fjern spaces så det passer med screenshot i vejledningen.
Tryk Ctrl + C og skriv :wq og tryk Enter.

Hvis resultatet ikke er som nedenstående er der gået noget galt i formateringen:
deployment.apps/api edited

Step 20
Kør nedenstående kommando og se at READY nu er 1/1 og STATUS er Running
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

Hvis der står <pending> vent lidt og kør kommandoen igen.
Åben en browser tab og indtast http://<EXTERNAL-IP of web>. Jf. eksempel http://52.170.0.118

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

Hvis der står <pending> vent lidt og kør kommandoen igen.
Åben en browser tab og indtast http://<EXTERNAL-IP of web>. Jf. eksempel http://52.170.79.138


### Task 5
Step 1-4

## Exercise 4
### Task 1
Step 1-10
`$ kubectl scale deployment api --replicas=2`

Se at skaleringen er sket
`$ kubectl get pods`
```
NAME                   READY   STATUS    RESTARTS   AGE
api-56ffdf7ccf-fxf9p   0/1     Pending   0          3s
api-56ffdf7ccf-hqfs6   1/1     Running   0          134m
web-6c4d55bcc-7qmxz    1/1     Running   4          72m
```

Hvis den ene pod ser ud til at være fanget i status Pending kør følgende kommando
`$ kubectl describe pod api-56ffdf7ccf-fxf9p`

Her vil det måske fremgå at der mangler CPU resourcer

En måde at rette det på er at nedskalere kravet til CPU for api deployment
`$ kubectl edit deployment api`
Find cpu og ret fra 1 til 200m
Tryk Ctrl+C og skriv :wq for at gemme ændringerne

`$ kubectl get pods`

Der bør nu blive lavet nye api pods og der bør kunne startes 2 op.


### Task 2
Step 1-7 minus step 5, der beskriver hvad der skal rettes.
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

Der vil være 2 Running og 2 Pending api pods. Kopier NAME for en Pending pod og kør nedenstående kommando med NAME erstattet.
`$ kubectl describe pod NAME`

I bunden vil der kunne ses en besked
```
....
Events:
  Type     Reason            Age                  From               Message
  ----     ------            ----                 ----               -------
  Warning  FailedScheduling  84s (x2 over 2m29s)  default-scheduler  0/2 nodes are available: 2 node(s) didn't have free ports for the requestedpod ports.
```

Se Step 11 for forklaring på årsagen.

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
Scaling laves med, hvor <replicas> er erstattet med antallet af ønskede pods 
`$ kubectl scale deployment api --replicas=<replicas>`

Sletning af pod med, hvor NAME er erstattet med NAME for pod'en 
`$ kubectl delete pod NAME`