## Docker Commands

`docker images`

`docker ps`

`docker build -t piotrkowalski93/platformsservice:latest -f Dockerfile.Platforms .`

`docker run -p 8080:80 platformsservice:latest`

`docker kill 2866ed6b9182`

## K8s Commands

`kubectl apply -f .\platformsApi-deploy.yaml`

`kubectl apply -f .\platformsApi-np-srv.yaml`

`kubectl get deployments`

`kubectl get pods`

`kubectl get services`

`kubectl describe pod XXXXXX`

`kubectl describe deployment XXXXX`
