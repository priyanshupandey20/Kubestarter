# Kubestarter 🚀

A beginner-friendly Kubernetes project deployed on AWS EC2 using Kind.

## Technologies Used
- AWS EC2
- Ubuntu Linux
- Docker
- Kubernetes (Kind)
- kubectl
- YAML

## Project Structure
```text
nginx/
├── namespace.yml
├── deployment.yml
├── flask-app.yml
├── pod.yml
└── service.yml
```

## Deployment Commands

```bash
kubectl apply -f namespace.yml
kubectl apply -f deployment.yml
kubectl apply -f service.yml
```

## Verify Deployment

```bash
kubectl get namespaces
kubectl get deployments -n flask-app
kubectl get pods -n flask-app
kubectl get svc -n flask-app
```

## Author

**Priyanshu Pandey**

GitHub: https://github.com/priyanshupandey20
