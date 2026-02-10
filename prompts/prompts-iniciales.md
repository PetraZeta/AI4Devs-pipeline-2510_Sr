# Prompts Iniciales - Pipeline CI/CD con GitHub Actions

## Ejercicio: Pipeline de Backend (Tests, Build, Deploy a EC2)

**Herramienta utilizada:** Claude Code (claude.ai/code) con modelo Claude Opus 4.6
**Autor:** PB
**Fecha:** 2026-02-10

---

### Prompt 1: Contexto inicial y exploración del repositorio

**Solicitud (prompt del usuario):**

> En este ejercicio vamos a trabajar en la creación de un pipeline en GitHub Actions que nos permitirá pasar unos tests de backend, generar un build y desplegar el backend en un EC2. El pipeline se disparará con un push a una rama con un Pull Request abierto.
>
> [Se proporcionó la descripción completa del ejercicio con los 3 pasos: pre-requisitos, realizar el ejercicio, y entregarlo]

**Acciones del asistente:**

1. Clonó el repositorio `AI4Devs-pipeline-2510_Sr` desde GitHub
2. Exploró la estructura completa del proyecto:
   - `backend/` - Express/TypeScript con Prisma ORM
   - `frontend/` - React app
   - `.github/workflows/ci.yml` - Archivo vacío (placeholder)
   - `prompts/prompts.md` - Archivo vacío
3. Analizó archivos clave:
   - `backend/package.json` → Scripts: `test` (jest), `build` (tsc), `start` (node dist/index.js)
   - `backend/jest.config.js` → Preset ts-jest, entorno node
   - `backend/tsconfig.json` → Compila a `dist/`, target ES5
   - Tests (`candidateService.test.ts`, `positionService.test.ts`) → Ambos **mockean PrismaClient**, no necesitan BD real
   - `docker-compose.yml` → PostgreSQL con variables de `.env`
   - `backend/prisma/schema.prisma` → Incluye `binaryTargets: ["native", "debian-openssl-3.0.x"]` para compatibilidad Linux

**Conclusiones clave:**
- Los tests unitarios **no requieren base de datos** (usan `jest.mock('@prisma/client')`)
- El build es una compilación TypeScript estándar (`tsc` → `dist/`)
- Se necesita `prisma generate` antes de tests y build para generar el cliente

---

### Prompt 2: Diseño del pipeline

**Solicitud (preguntas de Claude Code):**

> - ¿Cuáles son tus iniciales? (para el nombre de la rama)
> - ¿Tienes ya una instancia EC2 configurada?
> - ¿Qué sistema operativo tiene tu EC2?

**Respuestas:** Iniciales PB, EC2 ya configurado, OS no seguro → usar secreto configurable

**Diseño propuesto por el asistente:**

Pipeline con 3 jobs secuenciales: `test → build → deploy`

| Job | Descripción |
|-----|-------------|
| **test** | Instala deps, genera Prisma client, ejecuta Jest |
| **build** | Compila TypeScript, sube artefacto (dist/ + prisma/) |
| **deploy** | Copia artefacto a EC2 vía SCP, instala deps y reinicia con PM2 vía SSH |

**Decisiones de diseño:**

1. **Trigger `pull_request`** en vez de `push`: El evento `pull_request` con tipos `opened, synchronize, reopened` se activa exactamente cuando se hace push a una rama que tiene un PR abierto contra `main`. Esto cumple el requisito del ejercicio.

2. **Jobs separados vs steps en un solo job**: Se optó por 3 jobs separados para:
   - Aislamiento limpio (cada job tiene un runner fresco)
   - Visibilidad clara en la UI de GitHub Actions
   - El deploy solo se ejecuta si test y build pasan

3. **`npm ci` en vez de `npm install`**: `npm ci` es más rápido y determinista en CI/CD porque instala exactamente lo que dice `package-lock.json`.

4. **Acciones de terceros para deploy**: Se usan `appleboy/scp-action` y `appleboy/ssh-action`, que son las acciones estándar de la comunidad para deploys SSH.

5. **PM2 para gestión de procesos**: PM2 mantiene la aplicación viva, la reinicia si crashea, y permite zero-downtime restarts.

---

### Prompt 3: Generación del pipeline.yml

**Solicitud implícita:** Generar el archivo `.github/workflows/pipeline.yml`

**Resultado:** Se creó el pipeline completo con:

```yaml
name: Backend CI/CD Pipeline

on:
  pull_request:
    branches: [main]
    types: [opened, synchronize, reopened]

jobs:
  test:      # Job 1 - Ejecuta tests unitarios
  build:     # Job 2 - Compila TypeScript y sube artefacto
  deploy:    # Job 3 - Copia a EC2 y reinicia con PM2
```

**Secretos de GitHub necesarios:**

| Secret | Descripción | Ejemplo |
|--------|-------------|---------|
| `EC2_HOST` | IP pública o DNS del EC2 | `54.123.45.67` |
| `EC2_USER` | Usuario SSH del EC2 | `ubuntu` o `ec2-user` |
| `EC2_SSH_KEY` | Clave privada SSH (contenido completo) | `-----BEGIN RSA PRIVATE KEY-----...` |

**Cómo configurar los secretos:**
1. Ir a Settings → Secrets and variables → Actions en tu repositorio de GitHub
2. Hacer clic en "New repository secret"
3. Añadir cada secreto con su nombre y valor

---

### Prompt 4: Prerequisitos en el EC2

**Nota:** Para que el deploy funcione, el EC2 debe tener instalado:

```bash
# Node.js (via nvm)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
source ~/.bashrc
nvm install 20

# PM2 (gestor de procesos)
npm install -g pm2

# (Opcional) PostgreSQL ya corriendo en el EC2 o accesible remotamente
# Configurar DATABASE_URL como variable de entorno en el EC2
```

---

## Resumen de archivos creados/modificados

| Archivo | Acción | Descripción |
|---------|--------|-------------|
| `.github/workflows/pipeline.yml` | Creado | Pipeline CI/CD completo |
| `prompts/prompts-iniciales.md` | Creado | Este documento de prompts |
