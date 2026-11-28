# Argo Rollouts: aplicación web Canary

Práctica local para Windows, Docker Desktop y Minikube. Aplicación propia HTML/CSS: V1 azul, V2 verde. No requiere Node.js, base de datos, GitHub, plugins de kubectl ni permisos administrativos adicionales si Docker y Minikube ya funcionan. Se necesita acceso a los registros de imágenes y a GitHub para la instalación inicial.

## 1. Preparar el entorno
Descomprime el ZIP y abre en VS Code la carpeta argo-rollouts-demo (la que contiene este README). Abre Docker Desktop, espera a que el motor esté listo y usa una terminal PowerShell en VS Code.

```powershell
docker info
minikube version
minikube start --driver=docker
minikube kubectl -- get nodes
```
El nodo debe aparecer Ready. Si minikube no se reconoce, reinicia VS Code; si sigue igual, solicita la instalación autorizada. Si Docker no inicia, solicita ayuda de soporte de la universidad.

## 2. Instalar Argo Rollouts (una sola vez por clúster)
```powershell
minikube kubectl -- create namespace argo-rollouts
minikube kubectl -- apply -n argo-rollouts -f https://github.com/argoproj/argo-rollouts/releases/latest/download/install.yaml
minikube kubectl -- rollout status deployment/argo-rollouts -n argo-rollouts --timeout=300s
```
Si el namespace ya existe, continúa con apply. Espera a que el controlador esté listo antes de seguir.

## 3. Construir y cargar las dos imágenes
```powershell
docker build -t argo-demo:v1 ./v1
docker build -t argo-demo:v2 ./v2
minikube image load argo-demo:v1
minikube image load argo-demo:v2
```
Si Docker Hub devuelve 401, inicia sesión en Docker Desktop o ejecuta `docker login` con tu propia cuenta. Si la red bloquea el acceso a registros o GitHub, solicita acceso autorizado. No continúes si algún build o load falla.

## 4. Desplegar V1
```powershell
minikube kubectl -- apply -f kubernetes/rollout-v1.yaml
minikube kubectl -- apply -f kubernetes/service.yaml
minikube kubectl -- get pods -l app=web-demo -L version -w
```
Espera a que los cinco Pods v1 estén 1/1 Running. Ctrl+C detiene la observación, no la aplicación.

Abre la página en una segunda terminal:
```powershell
minikube kubectl -- port-forward svc/web-demo 8080:80
```
Navega a http://localhost:8080. Verás V1 azul. Detén el port-forward con Ctrl+C antes de actualizar. Si 8080 está ocupado, usa 8081:80 y http://localhost:8081.

## 5. Demostrar Argo Rollouts
En la terminal principal:
```powershell
minikube kubectl -- apply -f kubernetes/rollout-v2.yaml
minikube kubectl -- get pods -l app=web-demo -L version -w
```
Argo crea una nueva ReplicaSet, deja aproximadamente cuatro Pods V1 y uno V2 durante una pausa de 90 segundos y continúa automáticamente hasta cinco V2. Puede haber Pods adicionales o en terminación de manera transitoria. Toma una captura durante la pausa. Ctrl+C para salir del watch después de ver cinco V2 listos.

```powershell
minikube kubectl -- get rollouts web-demo
minikube kubectl -- port-forward svc/web-demo 8080:80
```
Abre de nuevo http://localhost:8080 y verás V2 verde. El port-forward conecta a un solo Pod por sesión, no mide porcentajes de tráfico. El 20% representa réplicas, no una garantía de tráfico exacto. La pausa es temporal, sin evaluación automática de métricas.

## 6. Finalizar
Ctrl+C para cerrar el port-forward. Ejecuta `minikube stop` para conservar el clúster apagado. Para repetir, con Minikube activo elimina solo los recursos del proyecto:
```powershell
minikube kubectl -- delete -f kubernetes/rollout-v1.yaml -f kubernetes/service.yaml
```
Repite desde el paso 4. No apliques toda la carpeta kubernetes de una vez: contiene los manifiestos V1 y V2 del mismo Rollout.

## Explicación corta
Docker empaqueta las dos versiones de nuestra página, Minikube proporciona el clúster y Kubernetes ejecuta los Pods. Argo Rollouts controla el cambio: primero actualiza una de cinco réplicas, mantiene la pausa configurada y luego actualiza el resto. Así demostramos una entrega gradual.

## Referencias
- https://argoproj.github.io/argo-rollouts/installation/
- https://argoproj.github.io/argo-rollouts/features/canary/
- https://minikube.sigs.k8s.io/docs/start/

Validación: archivos YAML analizados y estructura verificada; no se ejecutó el clúster en un entorno Windows real.
