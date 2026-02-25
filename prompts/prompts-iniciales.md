# Prompts Iniciales - Pipeline CI/CD con GitHub Actions

## Descripción del ejercicio

Crear un pipeline en GitHub Actions que, tras un push a una rama con un Pull Request abierto, ejecute los tests del backend, genere un build y despliegue el backend en una instancia EC2 de AWS.

---

## Prompt 1: Análisis del proyecto y planificación

### Contexto
Necesitaba entender la estructura del proyecto base para definir qué pasos debía incluir el pipeline. El repo contenía una aplicación full-stack (React + Express/TypeScript/Prisma) con tests de Jest ya existentes.

### Prompt utilizado
```
Necesito crear un pipeline en GitHub Actions para este proyecto. Analiza la estructura:
- Backend Express + TypeScript con Prisma ORM
- Scripts disponibles: npm test (jest), npm run build (tsc), npm start
- Tests existentes que mockean Prisma (no necesitan DB)
- Deploy target: instancia EC2 con Node.js y PM2

Define los tickets técnicos necesarios para implementar el pipeline completo.
```

### Resultado
Se definieron 5 tickets técnicos:
1. Crear instancia EC2 en AWS
2. Configurar GitHub Secrets
3. Crear workflow ci.yml (test → build → deploy)
4. Probar pipeline completo
5. Documentación y entrega

---

## Prompt 2: Configuración de la instancia EC2

### Contexto
Necesitaba crear y configurar una instancia EC2 desde cero, sin experiencia previa con AWS.

### Prompt utilizado
```
Guíame paso a paso para crear una instancia EC2 para el ejercicio:
- Tipo: t3.micro (free tier)
- AMI: Amazon Linux 2023
- Necesito SSH, puerto 3010 para el backend y puerto 80 HTTP
- Instalar Node.js 18, npm y PM2
- Crear par de claves SSH (.pem) para conexión
```

### Resultado
Se creó la instancia EC2 con:
- Amazon Linux 2023, t3.micro
- Security Group con puertos 22, 80 y 3010
- Node.js v18.20.8, npm, PM2 6.0.14 instalados
- Par de claves SSH configurado y protegido (chmod 400)
- Carpeta ~/app creada para el deploy

---

## Prompt 3: Configuración de GitHub Secrets

### Contexto
El pipeline necesita acceso seguro a AWS y al EC2 sin exponer credenciales en el código.

### Prompt utilizado
```
¿Qué secretos necesito configurar en GitHub Actions para un pipeline que:
- Hace deploy a EC2 via SSH/SCP
- Usa credenciales AWS

Los secretos deben estar en Settings > Secrets and variables > Actions del fork.
```

### Resultado
Se configuraron 4 secretos en el repositorio:
- `AWS_ACCESS_ID`: ID de clave de acceso AWS
- `AWS_ACCESS_KEY`: Clave secreta de acceso AWS
- `EC2_INSTANCE`: IP pública de la instancia EC2
- `EC2_SSH_KEY`: Contenido completo del archivo .pem

---

## Prompt 4: Creación del workflow CI/CD

### Contexto
Este es el corazón del ejercicio. Necesitaba un workflow de GitHub Actions con 3 jobs encadenados: test, build y deploy.

### Prompt utilizado
```
Crea el archivo .github/workflows/ci.yml para un pipeline CI/CD con estas características:

Trigger: push a cualquier rama excepto main + pull_request (opened, synchronize, reopened)

Job 1 - Test:
- Ubuntu latest, Node.js 18
- npm ci en backend/
- npm test en backend/

Job 2 - Build (depende de test):
- npm ci + npx prisma generate + npm run build en backend/
- Subir artefacto con dist/, package.json, package-lock.json y prisma/

Job 3 - Deploy (depende de build, solo en push):
- Descargar artefacto
- Configurar clave SSH desde secreto EC2_SSH_KEY
- SCP de archivos al EC2
- SSH: npm ci --omit=dev, prisma generate, reiniciar con PM2
- Verificar deployment con curl

El backend usa Express + TypeScript + Prisma, escucha en puerto 3010.
Los tests mockean Prisma así que no necesitan base de datos.
```

### Resultado
Se generó el archivo `ci.yml` completo con los 3 jobs encadenados. El pipeline se ejecutó correctamente en GitHub Actions:
- ✅ Run Backend Tests (25s)
- ✅ Build Backend (18s)
- ✅ Deploy to EC2 (56s)

---

## Resumen de archivos generados/modificados

- `.github/workflows/ci.yml` - Workflow completo de CI/CD con 3 jobs
- `.gitignore` - Añadido *.pem para excluir claves SSH
- `prompts/prompts-iniciales.md` - Este archivo de documentación

## Comandos ejecutados

```bash
# Configuración AWS CLI
aws configure
aws sts get-caller-identity

# Setup del repositorio
git clone https://github.com/cronosConsulting/AI4Devs-pipeline-2510_Sr.git
cd AI4Devs-pipeline-2510_Sr
git remote add upstream https://github.com/PetraZeta/AI4Devs-pipeline-2510_Sr.git
git checkout -b pipeline-VSL

# Proteger clave SSH
chmod 400 ai4devs-pipeline-key.pem

# Configuración EC2 (via SSH)
sudo dnf install -y nodejs
sudo npm install -g pm2
mkdir -p ~/app

# Commit y push del pipeline
git add .github/workflows/ci.yml .gitignore
git commit -m "feat: add CI/CD pipeline with test, build and deploy to EC2"
git push origin pipeline-VSL
```

## Notas adicionales

- La instancia EC2 se creó en la región eu-north-1 (Estocolmo) en lugar de eu-south-2 (Madrid). No afecta al funcionamiento del ejercicio.
- Los tests del backend mockean Prisma, por lo que no requieren una base de datos real para ejecutarse en el pipeline.
- El job de deploy solo se ejecuta en eventos de push (no en pull_request) para evitar despliegues desde PRs externos.
- Se creó el PR #20 contra el repositorio original (PetraZeta:main). El pipeline se verificó funcionando en el fork mediante el trigger de push.
