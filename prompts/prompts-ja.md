# Registro de Prompts - CI/CD Pipeline

## Prompt 1: Configuración Inicial del Pipeline

**Contexto y Rol**
Eres un Ingeniero DevOps y Desarrollador Backend Senior experto en CI/CD y GitHub Actions.
Por favor, analiza el código fuente de este proyecto, prestando especial atención al archivo README.md y a los archivos de configuración de dependencias (para identificar el stack tecnológico, scripts de testing y comandos de build).

**Objetivo Principal**
Tu misión es crear y configurar un pipeline de CI/CD actualizando (o creando) el archivo .github/workflows/ci.yml. Este pipeline debe automatizar el testing, el build y el despliegue del backend en una instancia de Amazon EC2.

**Especificaciones del Pipeline**
1. Trigger (Disparador):
El workflow debe ejecutarse automáticamente ante el evento de un push a cualquier rama que tenga un Pull Request abierto (usa el evento pull_request de GitHub Actions).

2. Jobs y Pasos requeridos:
- Setup: Configurar el entorno adecuadamente según el lenguaje del proyecto e instalar dependencias.
- Testing: Ejecutar la suite de tests del backend.
- Build: Generar el artefacto de construcción (build) del backend.
- Deploy: Desplegar el artefacto generado en un servidor EC2.

**Consideraciones Técnicas y Mocks**
- Credenciales: Para el paso de despliegue en EC2, asume el uso de GitHub Secrets (ej. secrets.EC2_HOST, secrets.EC2_USERNAME, secrets.EC2_SSH_KEY). No incluyas credenciales en duro.
- Mocks: Si el proyecto actual carece de tests reales o de un servidor destino real, simula estas partes. Usa scripts mock en el workflow (por ejemplo, comandos de echo o scripts de bash simples) para que el pipeline se ejecute correctamente de principio a fin de forma conceptual.

**Entregables y Pasos a seguir**
Antes de escribir o modificar código, realiza lo siguiente:
1. Hazme cualquier pregunta técnica que necesites aclarar sobre el stack, las rutas o la estrategia de despliegue.
2. Genera un plan paso a paso detallando cómo vas a construir el archivo ci.yml.

**Importante:** Crea una carpeta prompts en la raíz del proyecto y agrega un archivo llamado prompts-ja.md y registra dentro de él este prompt exacto, junto con un espacio para registrar los siguientes prompts que utilicemos en esta sesión.

---
## Prompt 2: Confirmación de Estrategia

**Usuario:**
1. solo el backend
2. si, la idea es utilizar SSH
3. Mockea los test

---
## Prompt 3: Refinamiento del Pipeline

**Usuario:**
- la version del node establecida es la 18 en el pipeline, pero en el proyecto tiene la version 20, se podria tomar dinamicamente?
- creo que lo ideal es dejar como ultimo step en el pipeline de testing que realice un npm test
- desconozco el uses: appleboy/ssh-action@master, por que no utilizar actions/download-artifact@v4?

---
## Prompt 4: Clarificación sobre SSH-Action

**Usuario:**
- ok, pero el despliegue del backend en EC2 no se tiene que utilizar shh-action para comunicarse?
- ok, solo queria saber por que utilizase appleboy

---
## Prompt 5: [Espacio para futuro prompt]
