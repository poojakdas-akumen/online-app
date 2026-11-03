# CloudCart Helm chart

This chart deploys two Flask microservices:
- Frontend: 2 replicas by default, exposed using NodePort 30080.
- Product API: 2 replicas by default, internal ClusterIP Service.

## Prerequisites
- Minikube and kubectl working
- Helm 3 installed
- Images built into Minikube:
  - `frontend:v1`
  - `product-service:v1`

From the project root (the folder containing `frontend`, `product-service`, and this chart):

```powershell
minikube image build -t product-service:v1 .\product-service
minikube image build -t frontend:v1 .\frontend
```

Validate and install:

```powershell
helm lint .\cloudcart
helm template cloudcart .\cloudcart
helm install cloudcart .\cloudcart
```

Check:

```powershell
kubectl get pods
kubectl get deployments
kubectl get services
helm list
```

Open the website:

```powershell
minikube service cloudcart-frontend --url
```

Keep the command's terminal open if Minikube maintains a tunnel.

Alternatively:

```powershell
kubectl port-forward service/cloudcart-frontend 8080:5000
```

Then open `http://localhost:8080`.

## Change replica counts

```powershell
helm upgrade cloudcart .\cloudcart --set frontend.replicaCount=3 --set product.replicaCount=3
```

## Upgrade after changing application code

Rebuild with a new tag, for example `v2`, then upgrade:

```powershell
minikube image build -t frontend:v2 .\frontend
minikube image build -t product-service:v2 .\product-service
helm upgrade cloudcart .\cloudcart --set frontend.image.tag=v2 --set product.image.tag=v2
```

## Roll back

```powershell
helm history cloudcart
helm rollback cloudcart 1
```

## Uninstall

```powershell
helm uninstall cloudcart
```

This removes the Kubernetes resources managed by this Helm release. It does not delete local source files or Minikube images.
