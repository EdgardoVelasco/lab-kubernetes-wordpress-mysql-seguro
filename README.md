# lab-kubernetes-wordpress-mysql-seguro

Laboratorio práctico de Kubernetes para desplegar WordPress con MySQL persistente en Minikube usando Docker como driver.

El laboratorio cubre:

- Namespace
- ConfigMap
- Secret
- PersistentVolumeClaim
- Deployment
- Service
- Ingress
- NetworkPolicy
- ResourceQuota
- LimitRange

## Inicio rápido

```bash
minikube start --driver=docker
minikube addons enable ingress
kubectl apply -f manifests/
```

Agrega la resolución local del host:

```bash
echo "$(minikube ip) wordpress.local" | sudo tee -a /etc/hosts
```

Valida el despliegue:

```bash
kubectl get all -n wordpress-lab
kubectl get ingress -n wordpress-lab
kubectl get pvc -n wordpress-lab
```

Abre la aplicación:

```bash
curl -I http://wordpress.local
```

La guía completa está en [docs/laboratorio.md](docs/laboratorio.md).

## Limpieza

```bash
kubectl delete -f manifests/
minikube stop
```

