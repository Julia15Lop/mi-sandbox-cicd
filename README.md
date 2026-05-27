# MI Sandbox CI/CD ( Minikube AWX + Jenkins + NGINX Server)

Proyecto de laboratorio para demostrar una arquitectura básica de CI/CD con Jenkins y AWX, junto con un servidor de destino simulado (NGINX) dentro de Docker.
--- 

## CONTEXTO

<a name="Prerequisitos"></a>
## 1. Prerequisitos
| Tool | Tested version | Install command |
|------|----------------|-----------------|
| **Docker Desktop** (Linux containers) | ≥ 24.x | <https://www.docker.com/products/docker-desktop> |
| **Minikube** | 1.33+ | `choco install minikube` *(or download from <https://github.com/kubernetes/minikube/releases>)* |
| **kubectl** | 1.28+ | `choco install kubernetes-cli` |
| **Helm** | 3.14+ | `choco install kubernetes-helm` |
| **PowerShell** (or any terminal that can run Windows commands) | 7.x | Built‑in |

> **Tip:** Todos los camndo han sido ejecutados desde **PowerShell**. 

### Descripción

Este repositorio contiene una configuración de prueba para:

- Jenkins como servidor de integración continua (CI).
- AWX como orquestador de despliegue (CD) mediante llamadas a su API.
- Una máquina objetivo de desarrollo basada en Ubuntu que simula un servidor de aplicación convencional accesible por SSH y HTTP.

El proyecto está pensado como un entorno de sandbox para validar la integración entre pipelines de Jenkins y despliegues automatizados en AWX.

### Estructura del repositorio

- `docker-compose.yml` - Define los servicios de Jenkins y el servidor de destino de desarrollo (NGINX)
- `jenkins/Dockerfile` - Imagen personalizada de Jenkins con utilidades adicionales (`jq`, `curl`).
- `jenkins/Jenkinsfile` - Pipeline declarativo de Jenkins que construye una carga útil JSON y lanza un Job template de AWX.
- `DOCS_INTEGRATION.md` - Documentación técnica de la integración Jenkins → AWX.

### Servicios incluidos

- `jenkins`
  - Construye la imagen a partir de `./jenkins/Dockerfile`.
  - Expone los puertos `8080` (interfaz web) y `50000` (agentes remotos).
  - Usa el volumen `jenkins_data` para persistir datos de Jenkins.

- `srv-webapp-dev`
  - Basado en `ubuntu:22.04`.
  - Instala `openssh-server`, `nginx`, `python3` y `curl` al iniciar.
  - Habilita acceso SSH en el puerto `2222` del host.
  - Expone una aplicación web simple en el puerto `3000` del host.
  - Credenciales de acceso raíz (solo para pruebas): `root:rootpassword`.

### Repositorio 2: `my-ansible-projects`
Este repositorio es la `fuente de verdad` de la configuración de los servidores. Será configurado en el "Project" dentro de AWX. 

Estructura de archivos:
```text
my-ansible-projects/
├── README.md
├── webapp-awx/
    └── deploy_nginx.yml   # Playbook sincronizado y ejecutado
```

## EJECUCIÓN

### 1. Minikube AWX

<a name="start-minikube"></a>
### Inicia Minikube
```powershell
# Add Minikube & Docker to the PATH for this session (only needed once)
$env:PATH += ";C:\Program Files\Kubernetes\Minikube;C:\Program Files\Docker\Docker\resources\bin"

# Inicia un cluster utilizando el driver de Docker
minikube start --driver=docker --cpus=4 --memory=8192
```

*Optional*: Habilitar Ingress Controller (necesario si quieres exponer AWX via hostname). 

```powershell
minikube addons enable ingress
```
Comprobar si el cluster está arriba:
```powershell
kubectl cluster-info
kubectl get nodes
```
---
<a name="Instalar Helm"></a>
### Instalar Helm (si no lo tienes aún)
```powershell
helm version   # should show v3.xx.x
```
AWX Helm repository y refresca el índice:
```powershell
helm repo add awx-operator https://ansible.github.io/awx-operator/
helm repo update
```
---
<a name="Deploy-awx"></a>
### Deploy AWX via Helm chart
#### 4.1 Create a dedicated namespace
```powershell
kubectl create namespace awx
```
### 4.2 Install the AWX Operator
```powershell
helm install awx-operator awx-operator/awx-operator --namespace awx
# Esperar hasta que el operador esté disponible.
kubectl -n awx wait --for=condition=ready pod -l name=awx-operator --timeout=120s
```
### 4.3 Crear un AWX custom-resourceCreate an AWX custom‑resource
```powershell
# Save the manifest as awx.yaml
@"
apiVersion: awx.ansible.com/v1beta1
kind: AWX
metadata:
  name: awx-demo
spec:
  service_type: ClusterIP   # internal service – we’ll expose it later
  # OPTIONAL: set a fixed admin password (otherwise a random secret is created)
  # admin_password: "password123"
"@ | Out-File -Encoding utf8 awx.yaml

kubectl apply -f awx.yaml -n awx
```
> **Why `ClusterIP`?**  
> El servicio se encuentra dentro del cluster, evitando complicaciones del firewall. Se puede exponer el servicio con `minikube service` o `kubectl port-forward`.
---

<a name="expose-awx"></a>
## 5. Exponer la UI
### 5.1 Quick test – `minikube service`
```powershell
minikube service awx-demo-service --url -n awx
```
*El comando muestra la URL`http://127.0.0.1:XXXXX`. Mantener la terminal abierta - mientras el proceso esté en ejecución.*

### 5.2 Persistente port‑forward (ideal para el CI/Jenkins)
Ejecutar en background PowerShell :
```powershell
Start-Job -ScriptBlock {
  kubectl port-forward svc/awx-demo-service 8080:80 -n awx --address 0.0.0.0
}
```
*Para parar el forward después:*
```powershell
Get-Job | Where-Object {$_.ScriptBlock.ToString() -match 'port-forward'} | Remove-Job
```
**URL de acceso:** `http://localhost:8080` (o la URL del paso 5.1).
---

<a name="admin-password"></a>
## 6. Reset Admin Password
### 6.1 Retrieve the auto‑generated password (if you didn’t set `admin_password`)
```powershell
kubectl get secret awx-demo-admin-password -n awx -o jsonpath='{.data.password}' |
  ForEach-Object { [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String($_)) }
```
El comando indica la primera password.  
**Default username:** `admin`
### 6.2 Reset password (e.g., to `password123`)
```powershell
kubectl exec -n awx deployment/awx-demo-task -c awx-demo-task -- 
  awx-manage update_password --username=admin --password="password123"
```
*Optional*: Eliminar el secreto antiguo:
```powershell
kubectl delete secret awx-demo-admin-password -n awx
```
---

<a name="Verificar"></a>
## 7. Verficar el Deployment
```powershell
# Pods
kubectl get pods -n awx

Abrir la UI:
- **URL:** `http://localhost:8080` (or the URL by `minikube service`)
- **Login:** `admin` / **Password:** (or `password123` if you reset it).
Te abrirá la UI de AWX.
---

<a name="cleanup"></a>
## 9. Cleanup (eliminar todo )
```powershell
# Borrado del AWX custom resource
kubectl delete -f awx.yaml -n awx

# Desinstalar el operator
helm uninstall awx-operator -n awx

# Eliminar el namespace (sin recursos)
kubectl delete namespace awx

# Parar cualquier background port‑forward job
Get-Job | Where-Object {$_.ScriptBlock.ToString() -match 'port-forward'} | Remove-Job
```
Después del cleanup, `minikube stop` parará la VM.
```powershell
minikube stop
```
---


1. Abre una terminal en la carpeta del proyecto.
2. Ejecuta:

```bash
docker compose up --build -d
```

3. Accede a Jenkins en `http://localhost:8080`.
4. Conecta con el servidor de desarrollo en:
   - SSH: `ssh root@localhost -p 2222`
   - HTTP: `http://localhost:3000`
5. En Docker Desktop (en Windows) podrás encontrar el estado de los dos contenedores desplegados.

## Pipeline de Jenkins

El `Jenkinsfile` está configurado para:

- Recibir parámetros de pipeline:
  - `APLICATION`
  - `ENTORNO`
  - `VERSION`
- Usar una credencial de tipo `Secret Text` llamada `token-awx-api`.
- Enviar una petición POST a la API de AWX para lanzar un Job template.

> Nota: la URL de AWX en `jenkins/Jenkinsfile` es un ejemplo y debe adaptarse al entorno real de AWX.

## Recomendaciones

- Este proyecto es un entorno de prueba. No use las credenciales `root:rootpassword` en producción.
- Asegúrate de configurar correctamente las credenciales en Jenkins y los detalles de la API de AWX.
- Personaliza `AWX_URL` y los inventarios de AWX antes de usarlo en un despliegue real.

## Archivos útiles

- `docker-compose.yml`
- `jenkins/Dockerfile`
- `jenkins/Jenkinsfile`
- `DOCS_INTEGRATION.md`

## Licencia

Este repositorio no incluye una licencia específica. Añade un archivo `LICENSE` si deseas publicar el proyecto en GitHub con términos de uso claros.
