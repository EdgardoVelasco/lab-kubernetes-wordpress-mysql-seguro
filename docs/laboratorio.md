# Laboratorio: WordPress con MySQL persistente, Ingress y NetworkPolicy en Kubernetes

## 1. Nombre del laboratorio

**lab-kubernetes-wordpress-mysql-seguro**

## 2. Contexto empresarial

Una empresa necesita publicar un sitio interno de contenidos para su equipo de comunicación. El área de plataforma debe desplegar WordPress en Kubernetes, almacenar la base de datos de forma persistente, exponer el sitio mediante Ingress y restringir el acceso a MySQL para que solo la aplicación WordPress pueda comunicarse con la base de datos.

Este laboratorio simula esa necesidad usando Minikube con Docker como driver, imágenes públicas y manifiestos YAML declarativos.

## 3. Objetivo del laboratorio

El alumno desplegará una aplicación WordPress conectada a MySQL dentro de Kubernetes. Durante el proceso aprenderá a usar ConfigMaps, Secrets, PVCs, Deployments, Services, Ingress, NetworkPolicies y controles básicos de recursos.

## 4. Arquitectura del laboratorio

Componentes:

- **Namespace `wordpress-lab`**: aísla todos los recursos del laboratorio.
- **ConfigMap `wordpress-config`**: contiene valores no sensibles de conexión.
- **Secret `wordpress-db-secret`**: contiene credenciales de MySQL y WordPress.
- **PVC `mysql-data`**: persiste los datos de MySQL.
- **PVC `wordpress-content`**: persiste el contenido de WordPress.
- **Deployment `mysql`**: ejecuta la base de datos.
- **Deployment `wordpress`**: ejecuta la aplicación web.
- **Service `mysql`**: expone MySQL dentro del clúster.
- **Service `wordpress`**: expone WordPress dentro del clúster.
- **Ingress `wordpress`**: publica WordPress usando el host `wordpress.local`.
- **NetworkPolicy**: limita el acceso a MySQL y WordPress.
- **ResourceQuota y LimitRange**: definen límites básicos para el namespace.

Flujo de comunicación:

1. El usuario accede a `http://wordpress.local`.
2. El controlador Ingress de Minikube recibe la solicitud.
3. El Ingress envía el tráfico al Service `wordpress`.
4. El Service `wordpress` enruta hacia el Pod de WordPress.
5. WordPress consulta MySQL usando el Service `mysql`.
6. MySQL guarda sus datos en el PVC `mysql-data`.

```mermaid
flowchart LR
    U[Usuario] --> I[Ingress wordpress.local]
    I --> SW[Service wordpress]
    SW --> WP[Pod WordPress]
    WP --> SM[Service mysql]
    SM --> DB[Pod MySQL]
    DB --> PVC1[(PVC mysql-data)]
    WP --> PVC2[(PVC wordpress-content)]
```

## 5. Requisitos previos

- Docker instalado.
- Minikube instalado.
- kubectl instalado.
- Git instalado.
- GitHub CLI `gh` instalado y autenticado, si se desea publicar el repositorio remoto.

Validaciones sugeridas:

```bash
docker --version
minikube version
kubectl version --client
git --version
gh auth status
```

## 6. Preparación del entorno local

Inicia Minikube con Docker:

```bash
minikube start --driver=docker
```

Valida el clúster:

```bash
kubectl cluster-info
kubectl get nodes
```

Habilita el controlador Ingress:

```bash
minikube addons enable ingress
kubectl get pods -n ingress-nginx
```

Nota sobre NetworkPolicies: los manifiestos de NetworkPolicy se pueden crear en Minikube, pero la restricción real del tráfico depende del CNI usado por el clúster. Si tu Minikube no aplica NetworkPolicies, el recurso existirá aunque la prueba de bloqueo de tráfico no se comporte como se espera. Para una práctica enfocada en enforcement de red, inicia Minikube con un CNI compatible, por ejemplo Calico, además del driver Docker.

## 7. Estructura de archivos generada

| Archivo | Propósito |
|---|---|
| `manifests/00-namespace.yaml` | Crea el namespace `wordpress-lab`. |
| `manifests/01-configmap.yaml` | Define configuración no sensible de WordPress. |
| `manifests/02-secret.yaml` | Define credenciales para MySQL y WordPress. |
| `manifests/03-storage.yaml` | Crea PVCs para MySQL y contenido de WordPress. |
| `manifests/04-mysql.yaml` | Despliega MySQL con probes, recursos y volumen persistente. |
| `manifests/05-wordpress.yaml` | Despliega WordPress conectado a MySQL. |
| `manifests/06-services.yaml` | Crea Services internos para WordPress y MySQL. |
| `manifests/07-ingress.yaml` | Publica WordPress con el host `wordpress.local`. |
| `manifests/08-networkpolicy.yaml` | Restringe tráfico entrante hacia MySQL y WordPress. |
| `manifests/09-resource-controls.yaml` | Define ResourceQuota y LimitRange para el namespace. |
| `docs/laboratorio.md` | Documentación completa del laboratorio. |
| `README.md` | Resumen e inicio rápido. |

## 8. Construcción paso a paso

### Paso 1: Crear el namespace

```bash
kubectl apply -f manifests/00-namespace.yaml
kubectl get namespace wordpress-lab
```

Este manifiesto crea el espacio de trabajo aislado para el laboratorio.

### Paso 2: Crear configuración y credenciales

```bash
kubectl apply -f manifests/01-configmap.yaml
kubectl apply -f manifests/02-secret.yaml
kubectl get configmap,secret -n wordpress-lab
```

El ConfigMap contiene datos no sensibles. El Secret contiene contraseñas y usuario de base de datos.

### Paso 3: Crear almacenamiento persistente

```bash
kubectl apply -f manifests/03-storage.yaml
kubectl get pvc -n wordpress-lab
```

Minikube aprovisiona volúmenes para MySQL y WordPress. Espera estado `Bound`.

### Paso 4: Desplegar MySQL

```bash
kubectl apply -f manifests/04-mysql.yaml
kubectl rollout status deployment/mysql -n wordpress-lab
kubectl get pods -n wordpress-lab -l app.kubernetes.io/name=mysql
```

El Deployment de MySQL monta el PVC `mysql-data` en `/var/lib/mysql`.

### Paso 5: Crear Services

```bash
kubectl apply -f manifests/06-services.yaml
kubectl get svc -n wordpress-lab
```

Los Services permiten que WordPress encuentre MySQL por DNS interno.

### Paso 6: Desplegar WordPress

```bash
kubectl apply -f manifests/05-wordpress.yaml
kubectl rollout status deployment/wordpress -n wordpress-lab
kubectl get pods -n wordpress-lab -l app.kubernetes.io/name=wordpress
```

WordPress lee su configuración desde el ConfigMap y las credenciales desde el Secret.

### Paso 7: Publicar con Ingress

```bash
kubectl apply -f manifests/07-ingress.yaml
kubectl get ingress -n wordpress-lab
```

Agrega el host local:

```bash
echo "$(minikube ip) wordpress.local" | sudo tee -a /etc/hosts
```

Valida:

```bash
curl -I http://wordpress.local
```

### Paso 8: Aplicar políticas de red y controles de recursos

```bash
kubectl apply -f manifests/08-networkpolicy.yaml
kubectl apply -f manifests/09-resource-controls.yaml
kubectl get networkpolicy,resourcequota,limitrange -n wordpress-lab
```

Las NetworkPolicies restringen tráfico hacia MySQL y WordPress. Los controles de recursos limitan el consumo dentro del namespace.

## 9. Despliegue completo

También puedes desplegar todo de una vez:

```bash
kubectl apply -f manifests/
kubectl rollout status deployment/mysql -n wordpress-lab
kubectl rollout status deployment/wordpress -n wordpress-lab
```

## 10. Validaciones funcionales

Pods:

```bash
kubectl get pods -n wordpress-lab -o wide
```

Deployments:

```bash
kubectl get deployments -n wordpress-lab
kubectl describe deployment wordpress -n wordpress-lab
kubectl describe deployment mysql -n wordpress-lab
```

Services:

```bash
kubectl get svc -n wordpress-lab
kubectl describe svc wordpress -n wordpress-lab
kubectl describe svc mysql -n wordpress-lab
```

Ingress:

```bash
kubectl get ingress -n wordpress-lab
kubectl describe ingress wordpress -n wordpress-lab
curl -I http://wordpress.local
```

PVC:

```bash
kubectl get pvc -n wordpress-lab
kubectl describe pvc mysql-data -n wordpress-lab
kubectl describe pvc wordpress-content -n wordpress-lab
```

NetworkPolicies:

```bash
kubectl get networkpolicy -n wordpress-lab
kubectl describe networkpolicy mysql-allow-wordpress-only -n wordpress-lab
```

Logs:

```bash
kubectl logs deployment/mysql -n wordpress-lab
kubectl logs deployment/wordpress -n wordpress-lab
```

Eventos:

```bash
kubectl get events -n wordpress-lab --sort-by=.lastTimestamp
```

## 11. Pruebas que debe realizar el alumno

1. Acceder a `http://wordpress.local` y completar el asistente inicial de WordPress.
2. Crear una entrada de prueba en WordPress.
3. Eliminar el Pod de WordPress y validar que el contenido persiste:

```bash
kubectl delete pod -n wordpress-lab -l app.kubernetes.io/name=wordpress
kubectl rollout status deployment/wordpress -n wordpress-lab
```

4. Eliminar el Pod de MySQL y validar que la base de datos conserva la información:

```bash
kubectl delete pod -n wordpress-lab -l app.kubernetes.io/name=mysql
kubectl rollout status deployment/mysql -n wordpress-lab
```

5. Escalar WordPress temporalmente a dos réplicas:

```bash
kubectl scale deployment wordpress -n wordpress-lab --replicas=2
kubectl get pods -n wordpress-lab -l app.kubernetes.io/name=wordpress
kubectl scale deployment wordpress -n wordpress-lab --replicas=1
```

6. Verificar que MySQL solo acepta tráfico desde Pods con etiqueta de WordPress:

```bash
kubectl run tester -n wordpress-lab --rm -it --image=busybox:1.36 --restart=Never -- nc -vz mysql 3306
```

Con la NetworkPolicy activa, este Pod genérico no debería poder conectarse a MySQL.

Si la conexión funciona, revisa si tu clúster usa un CNI con soporte efectivo para NetworkPolicies. En algunos perfiles básicos de Minikube las políticas se crean, pero no se aplican al tráfico.

7. Consultar los límites del namespace:

```bash
kubectl describe resourcequota wordpress-lab-quota -n wordpress-lab
kubectl describe limitrange wordpress-lab-limits -n wordpress-lab
```

## 12. Errores comunes y solución

| Problema | Diagnóstico | Solución |
|---|---|---|
| `ImagePullBackOff` | `kubectl describe pod <pod> -n wordpress-lab` | Verifica conectividad a internet y nombre de imagen. |
| `CrashLoopBackOff` en WordPress | `kubectl logs deployment/wordpress -n wordpress-lab` | Revisa credenciales, host de base de datos y estado de MySQL. |
| Pods en `Pending` | `kubectl describe pod <pod> -n wordpress-lab` | Revisa PVCs, recursos disponibles y eventos del scheduler. |
| Ingress no responde | `kubectl get pods -n ingress-nginx` y `kubectl describe ingress wordpress -n wordpress-lab` | Habilita `minikube addons enable ingress` y revisa `/etc/hosts`. |
| Servicio no accesible | `kubectl describe svc <service> -n wordpress-lab` | Confirma que los selectors coinciden con las etiquetas de los Pods. |
| Namespace incorrecto | `kubectl get all -A` | Usa siempre `-n wordpress-lab` o define el namespace en el contexto actual. |
| PVC no queda en `Bound` | `kubectl describe pvc <pvc> -n wordpress-lab` | Revisa el provisionador de Minikube y la clase de almacenamiento por defecto. |

## 13. Limpieza del laboratorio

Eliminar todos los recursos desde los manifiestos:

```bash
kubectl delete -f manifests/
```

Eliminar el namespace completo:

```bash
kubectl delete namespace wordpress-lab
```

Detener Minikube:

```bash
minikube stop
```

Eliminar el clúster local:

```bash
minikube delete
```

## 14. Resumen de aprendizaje

En este laboratorio aprendiste a desplegar una aplicación web con base de datos en Kubernetes, separar configuración sensible y no sensible, usar almacenamiento persistente, exponer servicios con Ingress, aplicar políticas de red y controlar recursos en un namespace. También practicaste validaciones operativas con `kubectl`, revisión de eventos, lectura de logs y limpieza de recursos.
