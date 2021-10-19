## Docker Commands

***

### General Commands

`docker images`

`docker ps`

`docker kill`

### Platforms Service

`docker build -t piotrkowalski93/platformsservice:latest -f Dockerfile.Platforms .`

`docker run -p 8080:80 platformsservice:latest`

### Commands Service

`docker build -t piotrkowalski93/commandsservice:latest -f Dockerfile.Commands .`

`docker run -p 8090:80 piotrkowalski93/commandsservice:latest`

## K8s Commands

***

`kubectl apply -f .\platformsApi-deploy.yaml`

`kubectl apply -f .\platformsApi-np-srv.yaml`

`kubectl get deployments`

`kubectl get pods`

`kubectl get services`

`kubectl describe pod XXXXXX`

`kubectl describe deployment XXXXX`

`kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.0.4/deploy/static/provider/cloud/deploy.yaml`

`kubectl create secret generic mssql --from-literal=SA_PASSWORD="**********"`

### EntityFramework Core commands

***

`dotnet tool install --global dotnet-ef`

`dotnet ef migrations add InitialCreate --project .\Platforms.Domain\ --startup-project .\Platforms.Api\`

