This is just sample kubernets learing project using deployment

 Summary:-
    Create a cluster with 1 masternode and 2 workernodes , deploying any sample application using deployment , set up full fledge monitoring to it using dyntrace tool - validate nodes , namespaces , pods , services are reflecting or not

    Prerequests for doing this
        AWS CLI
        Kubctl
        Kops
        Aws account configured
        Helm

 1. Creating a cluster   
    - I am using eu-north-1 zone hence using location constraint for creating s3 bucket, this s3 bucket will store every thing, For creating cluster i need s3 bucket
      Created using 
            aws s3api create-bucket \
  --bucket kops-dt-hemant \
  --region eu-north-1 \
  --create-bucket-configuration LocationConstraint=eu-north-1

     --Creating cluster with one master node and 2 control nodes master node size t3.large , control nodes t3.medium for storing all these configuration using s3 bucket             which i created before -  kops-dt-hemant

          Created cluster using 
       kops create cluster \
         --name ${CLUSTER_NAME} \
           --zones eu-north-1a,eu-north-1b,eu-north-1c \
         --node-count 2 \
        --node-size t3.medium \
       --master-size t3.medium \
        --master-count 1 \
      --dns private \
      --topology public \
       --yes

      Validating cluster 

           kops validate cluster

         output:-
               [ec2-user@ip-172-31-23-238 kubernates]$ kops validate cluster
Using cluster from kubectl context: mycluster.k8s.local

Validating cluster mycluster.k8s.local

INSTANCE GROUPS
NAME                            ROLE            MACHINETYPE     MIN     MAX     SUBNETS
control-plane-eu-north-1a       ControlPlane    t3.large        1       1       eu-north-1a
nodes-eu-north-1a               Node            t3.medium       1       1       eu-north-1a
nodes-eu-north-1b               Node            t3.medium       1       1       eu-north-1b
nodes-eu-north-1c               Node            t3.medium       0       0       eu-north-1c

NODE STATUS
NAME                    ROLE            READY
i-0110a689fbc837dee     node            True
i-0bf2eaa627c467cfb     node            True
i-0ddd4e44e44c2722a     control-plane   True

Your cluster mycluster.k8s.local is ready

To check nodes - use kubectl get nodes
  output:- 
    [ec2-user@ip-172-31-23-238 kubernates]$ kubectl get nodes
NAME                  STATUS   ROLES           AGE   VERSION
i-0110a689fbc837dee   Ready    node            51m   v1.34.0
i-0bf2eaa627c467cfb   Ready    node            51m   v1.34.0
i-0ddd4e44e44c2722a   Ready    control-plane   53m   v1.34.0

2.INSTALLING NGNIX USING DEPLOYMENT WITH 3 REPLICAS

     created a file nginx-app.yaml

        Contents in a file
[ec2-user@ip-172-31-23-238 kubernates]$ cat nginx-app.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: demo-nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: demo-nginx
  template:
    metadata:
      labels:
        app: demo-nginx
    spec:
      containers:
      - name: nginx
        image: nginx:stable
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: demo-nginx-lb
spec:
  type: LoadBalancer
  selector:
    app: demo-nginx
  ports:
  - port: 80
    targetPort: 80


 vERIFICATION OF DEPLOYMET AND REPLICAS

     [ec2-user@ip-172-31-23-238 kubernates]$ kubectl get deploy
NAME         READY   UP-TO-DATE   AVAILABLE   AGE
demo-nginx   3/3     3            3           52m
[ec2-user@ip-172-31-23-238 kubernates]$ kubectl get rs
NAME                    DESIRED   CURRENT   READY   AGE
demo-nginx-6859686dcd   3         3         3       53m
[ec2-user@ip-172-31-23-238 kubernates]$ kubectl get pods -l app=demo-nginx -o wide
NAME                          READY   STATUS    RESTARTS   AGE   IP             NODE                  NOMINATED NODE   READINESS GATES
demo-nginx-6859686dcd-kswjz   1/1     Running   0          53m   100.96.1.94    i-0bf2eaa627c467cfb   <none>           <none>
demo-nginx-6859686dcd-nrvfj   1/1     Running   0          53m   100.96.3.103   i-0110a689fbc837dee   <none>           <none>
demo-nginx-6859686dcd-v6hpf   1/1     Running   0          53m   100.96.3.162   i-0110a689fbc837dee   <none>           <none>
[ec2-user@ip-172-31-23-238 kubernates]$ kubectl get svc demo-nginx-lb
NAME            TYPE           CLUSTER-IP      EXTERNAL-IP                                                               PORT(S)        AGE
demo-nginx-lb   LoadBalancer   100.71.14.246   ae1236d8502d547ec86e9197109a4bc5-678331010.eu-north-1.elb.amazonaws.com   80:31275/TCP   53m


Pods created succesfully
Application Accessble to outside successfully by using http://ae1236d8502d547ec86e9197109a4bc5-678331010.eu-north-1.elb.amazonaws.com


         <img width="1473" height="478" alt="image" src="https://github.com/user-attachments/assets/8b688805-3a30-4688-8bfe-c3f4b1ece8eb" />

3.Monitoring in dynatrace

   1. getting operator kubectl apply -f https://github.com/Dynatrace/dynatrace-operator/releases/latest/download/kubernetes.yaml

     crating dynakube.yaml


        contents in dynakube.yaml
            
apiVersion: v1
data:
  apiToken: ZHQwYzAxLkFTRENEUllaWjRLVTJOTVhLT0YyM1M3WS5ONjRGS1lFWUtNNEhaSkpNQ1NFR1NKSkVCSzRHSkFaSTY2T0hUTkdVRFYySzYzRERFQ0tMN1FZQUxLSFNSNUlX
  dataIngestToken: ZHQwYzAxLk1RN1hUWDdMNlhRM1BGTktaNUNKSjdIUi5DUzdFTkRZTFo2Qk5BTlE1QVdYS0xKNzJOWUM1U0FQQ0VONjVDQjNZM1VDSDRJRE1HV0o0U0JGVFVWWFg2TDdS
kind: Secret
metadata:
  name: deploymet-cluster1
  namespace: dynatrace
  labels:
    dynatrace.com/created-by: "dynatrace.kubernetes"
type: Opaque
---
apiVersion: dynatrace.com/v1beta5
kind: DynaKube
metadata:
  name: deploymet-cluster1
  namespace: dynatrace
  labels:
    dynatrace.com/created-by: "dynatrace.kubernetes"
  annotations:
    feature.dynatrace.com/k8s-app-enabled: "true"
# Link to api reference for further information: https://docs.dynatrace.com/docs/ingest-from/setup-on-k8s/reference/dynakube-parameters
spec:
  apiUrl: https://raf06562.live.dynatrace.com/api
  metadataEnrichment:
    enabled: true
  oneAgent:
    hostGroup: deployemt-cluster
    cloudNativeFullStack:
      tolerations:
        - effect: NoSchedule
          key: node-role.kubernetes.io/master
          operator: Exists
        - effect: NoSchedule
          key: node-role.kubernetes.io/control-plane
          operator: Exists
  activeGate:
    capabilities:
      - routing
      - kubernetes-monitoring
      - debugging
    resources:
      requests:
        cpu: 500m
        memory: 1.5Gi
      limits:
        cpu: 1000m
        memory: 1.5Gi
  logMonitoring: {}
  telemetryIngest:
    protocols:
      - jaeger
      - otlp
      - statsd
      - zipkin
    serviceName: telemetry-ingest
   #NOTE:_ All these Ips and tokens are not valid now..hence kept in open 

   Applyed using kubectl apply -f dynakube.yaml


       Dynatrace integration completed successfuly

          [ec2-user@ip-172-31-23-238 kubernates]$ kubectl -n dynatrace get pods
NAME                                  READY   STATUS    RESTARTS   AGE
deploymet-cluster1-activegate-0       1/1     Running   0          41m
deploymet-cluster1-oneagent-5cqmc     1/1     Running   0          41m
deploymet-cluster1-oneagent-nl8l6     1/1     Running   0          41m
deploymet-cluster1-oneagent-p8dvk     1/1     Running   0          41m
deploymet-cluster1-otel-collector-0   1/1     Running   0          41m
dynatrace-operator-6c6c4d8dbd-sbhvj   1/1     Running   0          43m
dynatrace-webhook-6d85cd7d47-gpwzr    1/1     Running   0          43m
dynatrace-webhook-6d85cd7d47-ls9rt    1/1     Running   0          43m


Validating in dyntrace UI

    Cluster is reflected

    <img width="1583" height="455" alt="image" src="https://github.com/user-attachments/assets/8e3ce316-a32d-40ca-a6c8-90f4d4f67704" />

Master node and worker node reflected

   <img width="1587" height="556" alt="image" src="https://github.com/user-attachments/assets/743780aa-fa86-4ac4-91f0-14a0c977b0fd" />

All Name spaces Refelcted

  <img width="1599" height="666" alt="image" src="https://github.com/user-attachments/assets/1fcc0f94-0157-4b0e-bfc9-4362e6873c20" />


Pods Reflected

  <img width="1603" height="830" alt="image" src="https://github.com/user-attachments/assets/f067a923-1453-4dc0-9197-b4458086caec" />

Services Reflected

<img width="1617" height="775" alt="image" src="https://github.com/user-attachments/assets/f04436f9-d7c3-4430-961b-0dc541ce2c60" />

Containers Reflected

<img width="934" height="809" alt="image" src="https://github.com/user-attachments/assets/3ee3fe89-f279-4df9-bc94-70968f9c01e6" />

Over-view dashboard


  <img width="1772" height="839" alt="image" src="https://github.com/user-attachments/assets/e1cea138-498a-4fc7-a210-832cf86e1e4a" />

<img width="1794" height="804" alt="image" src="https://github.com/user-attachments/assets/b19cf9e8-766b-4baf-9da9-904673a39b2e" />

Kubernater componets getting monitored in masternode

   <img width="1488" height="784" alt="image" src="https://github.com/user-attachments/assets/a6d3f364-8e73-4d8b-afde-69b854955743" />
