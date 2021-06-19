Map kubectl to aks :  
```az aks get-credentials --resource-group remstravaactivities --name remstrava```  
```az aks get-credentials --resource-group stravaactivities --name aksremstrava```

Access Kubernetes dashboard : https://kubernetes.io/docs/tasks/access-application-cluster/web-ui-dashboard/  

- az aks get-credentials --resource-group stravaactivities --name aksremstrava--admin
- az aks install-cli
- kubectl proxy
- http://localhost:8001/api/v1/namespaces/kubernetes-dashboard/services/https:kubernetes-dashboard:/proxy/#/workloads?namespace=default


Create public IP address 
```
az network public-ip create --resource-group MC_remstravaactivities_remstrava_centralus --name myAKSPublicIP --sku Standard --allocation-method static --query publicIp.ipAddress -o tsv
```

Create a namespace for your ingress resources:  
`kubectl create namespace ingress-basic`

Add the ingress-nginx repository:  
`helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx`

Use Helm to deploy an NGINX ingress controller:  
```
helm install nginx-ingress ingress-nginx/ingress-nginx --namespace ingress-basic     --set controller.replicaCount=2 --set controller.nodeSelector."beta\.kubernetes\.io/os"=linux     --set defaultBackend.nodeSelector."beta\.kubernetes\.io/os"=linux --set controller.admissionWebhooks.patch.nodeSelector."beta\.kubernetes\.io/os"=linux  --set controller.service.loadBalancerIP="52.182.210.117" --set controller.service.annotations."service\.beta\.kubernetes\.io/azure-dns-label-name"="remstrava"
```

Get all namespaces: 
`--all-namespaces`

See logs of a container that does not start properly
```
kubectl --v=8 logs  remstravafrontend-b99c95767-m5lx6 -n remstrava
```