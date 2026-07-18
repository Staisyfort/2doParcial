# Laboratorio de Ansible con Docker

Este proyecto consiste en un laboratorio para configurar y administrar dos servidores Linux utilizando Docker, administrándolos mediante Ansible.

## 🎯 Objetivo de la práctica
El objetivo principal de esta práctica es aprender a orquestar y automatizar tareas de administración de sistemas sobre múltiples contenedores Docker (simulando servidores Linux independientes) usando Ansible. Específicamente:
- Desplegar dos servidores basados en Ubuntu 24.04 mediante Docker Compose.
- Preparar los entornos instalando Python 3 en cada contenedor.
- Definir un inventario local en Ansible usando el conector nativo de Docker (`ansible_connection=docker`).
- Desarrollar un Playbook que automatice la obtención de información básica del host, creación de directorios (tanto individuales como estructurados por medio de loops), generación de archivos y depuración basada en condiciones específicas de la distribución del sistema operativo.

---

## 🚀 Guía de Uso

### 1. Iniciar los contenedores (Servidores Docker)
Para construir e iniciar los servidores en segundo plano, ejecute el siguiente comando desde la raíz del proyecto (`ansible-lab`):

```bash
docker compose up -d
```

Puede comprobar que ambos servidores están activos y corriendo con:

```bash
docker ps
```

### 2. Preparar los contenedores (Instalar Python 3)
Ansible requiere de Python en los hosts remotos para ejecutar sus módulos. Ejecute los siguientes comandos para actualizar el gestor de paquetes e instalar Python 3 en ambos servidores:

**Servidor 1:**
```bash
docker exec server1 apt update
docker exec server1 apt install -y python3
```

**Servidor 2:**
```bash
docker exec server2 apt update
docker exec server2 apt install -y python3
```

### 3. Verificar conexión con Ansible
Antes de ejecutar el playbook, compruebe que Ansible se puede comunicar correctamente con los dos contenedores a través de la conexión Docker utilizando el comando `ping`:

```bash
ansible docker -i inventory.ini -m ping
```

### 4. Ejecutar el Playbook de Ansible
Para iniciar la ejecución del playbook de manera limpia y sin advertencias, ejecute el siguiente comando indicando la ruta del archivo de configuración:

```bash
ANSIBLE_CONFIG=ansible.cfg ansible-playbook -i inventory.ini playbook.yml
```

---

## 📸 Evidencia de Ejecución Exitosa

A continuación se muestra una captura de pantalla del resultado de la ejecución del Playbook de Ansible:

![Ejecución Exitosa de Ansible](screenshot.jpg)

---

## 📂 Estructura del Proyecto

El repositorio está organizado de la siguiente manera:
```text
ansible-lab/
├── docker-compose.yml   # Definición de los servidores Docker
├── inventory.ini        # Archivo de inventario para Ansible
├── playbook.yml         # Playbook con las tareas automatizadas
├── screenshot.jpg       # Captura de pantalla de la ejecución exitosa
└── README.md            # Documentación del proyecto (este archivo)
```
