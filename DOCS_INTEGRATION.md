# Documentación de Integración: Jenkins ➔ AWX

Este documento detalla el análisis técnico  y los mecanismos de integración entre Jenkins (CI) y AWX (CD) para el despliegue en servidores convencionales/virtualizados.


## Arquitectura del Entorno No Productivo (Piloto)
* **Orquestador de Despliegue**: AWX desplegado en un cluster local con Minikube.
* **Servidor de Destino:** Contenedor docker `srv-webapp-dev`simulando una máquina virtual accesible por SSH (Puerto 2222) y exponiendo una aplicación en el puerto 3000
* *Nota para producción*: esta arquitectura debe escalar horizontalmente en producción usando XXX

---

## 1. Estrategia de Autenticación y Autorización (Subtarea 1.1)

Para la comunicación segura entre Jenkins y la API REST de AWX, se ha analizado el protocolo **OAuth2**.

### Mecanismo Elegido
* **Método:** Personal Access Token (PAT) asociado a Usuario de Servicio.
* **Justificación:** Permite una integración directa y desacoplada sin necesidad de gestionar flujos complejos de intercambio de credenciales dinámicas en el sandbox, manteniendo la trazabilidad de las acciones en el log de auditoría de AWX.

### Configuración del Alcance (Scope)
El token requiere estrictamente un alcance de **Escritura (Write)**.
* **Por qué:** El rol del pipeline de Jenkins requiere invocar el endpoint `/launch/` de los Job Templates, lo cual constituye una mutación de estado en el orquestador. Un scope de tipo *Read* provocaría un rechazo de la petición (HTTP 403).

---

## 2. Invocación de la API REST (Subtarea 1.2)
*En desarrollo, comando curl para pruebas. 


---

## 3. Gestión Segura de Credenciales en Jenkins (Subtarea 1.3)

*En desarrollo... (Aquí explicaremos el tipo Secret Text y el bloque de código del Jenkinsfile)*

---

## 4. Modelado del Payload y Variables Dinámicas (Subtarea 1.4)
*En desarrollo... (Aquí definiremos el JSON con app_name, env_target, version, etc.)*