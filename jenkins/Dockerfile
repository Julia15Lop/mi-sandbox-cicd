FROM jenkins/jenkins:lts-jdk17

USER root
# Instalar curl y utilidades de JSON para los pipelines de Jenkins
RUN apt-get update && apt-get install -y jq curl && rm -rf /var/lib/apt/lists/*

USER jenkins