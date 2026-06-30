## Start minicube
```
minikube start --driver=docker
```

## Create docker image
```
cd frontend
docker build -t mhraju069/chatapp-frontend .
docker push mhraju069/chatapp-frontend:latest

cd backend
docker build -t mhraju069/chatapp-backend .
docker push mhraju069/chatapp-backend:latest
```


## Apply k8s manifests
```
kubectl apply -f mongodb-pv.yml
kubectl apply -f mongodb-pvc.yml
kubectl apply -f deployment-backend.yml
kubectl apply -f deployment-frontend.yml
kubectl apply -f service-backend.yml
kubectl apply -f service-frontend.yml
```

## Check all the services
```
kubectl get all
```

## port-forward to access

```
sudo -E kubectl port-forward svc/frontend 80:80 &
sudo -E kubectl port-forward svc/backend 5001:5001 &
```

## Access the app
* Frontend
```
http://localhost
```

* Backend
```
http://localhost:5001
```
