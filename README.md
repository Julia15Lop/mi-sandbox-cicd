# MI Sandbox CI/CD ( Minikube AWX + Jenkins + NGINX Server)

Proyecto de laboratorio para demostrar una arquitectura básica de CI/CD con Jenkins y AWX, junto con un servidor de destino simulado (NGINX) dentro de Docker.

## Descripción

Este repositorio contiene una configuración de prueba para:

- Jenkins como servidor de integración continua (CI).
- AWX como orquestador de despliegue (CD) mediante llamadas a su API.
- Una máquina objetivo de desarrollo basada en Ubuntu que simula un servidor de aplicación convencional accesible por SSH y HTTP.

El proyecto está pensado como un entorno de sandbox para validar la integración entre pipelines de Jenkins y despliegues automatizados en AWX.

## Estructura del repositorio

- `docker-compose.yml` - Define los servicios de Jenkins y el servidor de destino de desarrollo (NGINX)
- `jenkins/Dockerfile` - Imagen personalizada de Jenkins con utilidades adicionales (`jq`, `curl`).
- `jenkins/Jenkinsfile` - Pipeline declarativo de Jenkins que construye una carga útil JSON y lanza un Job template de AWX.
- `DOCS_INTEGRATION.md` - Documentación técnica de la integración Jenkins → AWX.

## Servicios incluidos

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

## Cómo ejecutar

1. Abre una terminal en la carpeta del proyecto.
2. Ejecuta:

```bash
docker compose up --build -d
```

3. Accede a Jenkins en `http://localhost:8080`.
4. Conecta con el servidor de desarrollo en:
   - SSH: `ssh root@localhost -p 2222`
   - HTTP: `http://localhost:3000`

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
