# Despliegue Backend a AWS EC2

## Cuándo se ejecuta

El pipeline se dispara cuando **haces push a una rama que tiene un Pull Request abierto** (eventos `pull_request` con tipo `opened` o `synchronize`).

## Pasos del pipeline

1. **Tests** – Ejecuta `npm test` en `backend/`.
2. **Build** – Ejecuta `npm run build` y genera el artefacto (dist, package.json, prisma, etc.).
3. **Deploy** – Solo si tests y build pasan: copia el artefacto al EC2 por SSH, instala dependencias, genera Prisma y reinicia la app con PM2.

## Secrets en GitHub

Configura en **Settings → Secrets and variables → Actions**:

| Secret | Obligatorio | Descripción |
|--------|-------------|-------------|
| `EC2_INSTANCE` | Sí | IP pública o hostname del EC2 (ej. `ec2-12-34-56-78.compute.amazonaws.com`). |
| `EC2_SSH_PRIVATE_KEY` | Sí | Contenido completo del archivo `.pem` de la clave del EC2 (el que descargaste al crear la instancia). |
| `EC2_SSH_USER` | No | Usuario SSH. Por defecto `ubuntu`. En **Amazon Linux** usa `ec2-user`. |
| `AWS_ACCESS_ID` | No (para este workflow) | Reservado para futuros pasos con AWS CLI. |
| `AWS_ACCESS_KEY` | No (para este workflow) | Reservado para futuros pasos con AWS CLI. |

## Preparación del EC2 (una sola vez)

En la instancia EC2 debe estar instalado:

1. **Node.js 20** (o la versión que use el backend).
2. **PM2** (gestor de procesos):  
   `npm install -g pm2`
3. **Carpeta del backend**: el workflow despliega en `~/backend/` en el usuario SSH (`ubuntu` o `ec2-user`).

Asegúrate de que el **Security Group** del EC2 permita:
- **SSH (22)** desde las IPs de GitHub Actions (o 0.0.0.0/0 si lo necesitas).
- **Puerto de la API (3010)** si quieres acceder al backend desde fuera (o solo desde un balanceador/otro servicio).

## Primera ejecución en el servidor

La primera vez, en el EC2 no existirá el proceso PM2 `backend`. El script hace:

`pm2 restart backend || pm2 start dist/index.js --name backend`

Así que el primer deploy crea el proceso y los siguientes lo reinician.
