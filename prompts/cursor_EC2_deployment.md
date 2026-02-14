# Backend architecture and testing for deployment
_Exported on 2/8/2026 at 19:05:59 GMT+1 from Cursor (2.4.28)_

---

**User**

Eres un experto arquitecto Full Stack y necesito que analices la carpeta @backend/ y me des una explicación de lo que hay desarrollado. Indica, también, si existe algún tipo de test. Mi idea es generar un workflow automático de despliegue que valide los test que están desarrollados.

---

**Cursor**


Analizando la carpeta `backend/` para entender la estructura y si hay tests.



Revisando en detalle la configuración, el punto de entrada y los tests:



Revisando el contenido de los tests para resumir qué cubren:



Comprobando si existe un workflow de CI/CD en el repositorio:



Resumen del análisis y propuesta de workflow:

---

## Análisis del backend

### Stack y estructura

- **Runtime:** Node.js  
- **Lenguaje:** TypeScript  
- **Framework:** Express  
- **ORM:** Prisma (PostgreSQL)  
- **Tests:** Jest + ts-jest  

La carpeta `backend/` sigue una **arquitectura en capas**:

| Capa | Ubicación | Contenido |
|------|-----------|-----------|
| **Dominio** | `src/domain/models/` | Modelos de negocio: `Candidate`, `Application`, `Position`, `Company`, `Employee`, `Interview`, `InterviewFlow`, `InterviewStep`, `Education`, `WorkExperience`, `Resume`. |
| **Aplicación** | `src/application/services/` | Lógica de negocio: `candidateService`, `positionService`, `fileUploadService`; `validator` para validación de candidatos. |
| **Presentación** | `src/presentation/controllers/` | Controladores HTTP que orquestan servicios y respuestas. |
| **Rutas** | `src/routes/` | Rutas Express: `candidateRoutes`, `positionRoutes`. |

### API expuesta

- **`/`** – Health / bienvenida  
- **`/candidates`** – POST (alta candidato), GET `/:id` (candidato por id), PUT `/:id` (actualizar etapa de candidato)  
- **`/upload`** – POST subida de archivos (Multer)  
- **`/positions`** – GET (listar posiciones), GET `/:id/candidates`, GET `/:id/interviewflow`  

Documentación OpenAPI en `api-spec.yaml` (AI4Devs Candidate API).

### Base de datos (Prisma)

- **PostgreSQL** (URL en `schema.prisma`; en producción debería venir de variables de entorno).  
- Entidades: candidatos, educación, experiencia, CVs, empresas, empleados, posiciones, flujos de entrevista, pasos de entrevista, aplicaciones e interviews.  
- Migraciones en `prisma/migrations/`, seed en `prisma/seed.ts`.

### Scripts disponibles (`package.json`)

- `npm run dev` – desarrollo con ts-node-dev  
- `npm run build` – compilación TypeScript  
- `npm start` – ejecutar `dist/index.js`  
- **`npm test`** – ejecuta Jest  
- `npm run start:prod` – build + start  
- `prisma:generate`, `prisma:init`  

---

## Tests existentes

Sí hay tests: **4 archivos** con **Jest**:

| Archivo | Qué prueba |
|---------|------------|
| `candidateService.test.ts` | `updateCandidateStage`: actualiza etapa de candidato y devuelve la aplicación actualizada (Prisma mockeado). |
| `positionService.test.ts` | `getCandidatesByPositionService`: devuelve candidatos por posición con nombre completo, paso actual y puntuación media (Prisma mockeado). |
| `candidateController.test.ts` | `updateCandidateStageController`: responde 200 y JSON esperado cuando el servicio devuelve éxito (servicio mockeado). |
| `positionController.test.ts` | `getCandidatesByPosition`: responde 200 y lista de candidatos (servicio mockeado). |

**Configuración:** `jest.config.js` usa preset `ts-jest` y `testEnvironment: 'node'`. No hay tests E2E ni de integración con BD real; son tests unitarios con mocks.

**No hay tests** para: `addCandidate`, `getCandidateById`, `fileUploadService`, `getAllPositions`, `getInterviewFlowByPosition`, rutas ni `validator`.

---

## Workflow de despliegue que valida tests

Existe `.github/workflows/ci.yml` pero está vacío. Tiene sentido que el **despliegue automático** exija que los tests pasen. Propuesta: un workflow que:

1. Ejecute los tests del backend antes de cualquier paso de despliegue.  
2. Solo permita desplegar (o marcar el job de deploy como éxito) si los tests pasan.

Ejemplo de workflow que hace **CI (test + build)** y deja preparado un job de **deploy** que solo se ejecuta si CI pasa:



Creando el workflow de CI que ejecuta los tests y el build del backend como validación previa al despliegue:



Comprobando que los tests pasen localmente:



En este entorno `npm` no está disponible en el PATH, pero el workflow está pensado para ejecutarse en GitHub Actions, donde Node se configura con `actions/setup-node@v4`. En tu máquina puedes comprobar los tests con:

```bash
cd backend && npm test
```

---

## Resumen final

### Backend

- **API REST** en Express + TypeScript para candidatos y posiciones (reclutamiento).
- **Arquitectura en capas:** dominio → aplicación (servicios + validador) → presentación (controladores) → rutas.
- **Prisma** sobre PostgreSQL; documentación OpenAPI en `api-spec.yaml`.

### Tests

- **Sí hay tests:** 4 archivos Jest (2 servicios + 2 controladores), todos unitarios con mocks.
- **Comando:** `npm test` en la carpeta `backend`.
- **Cobertura actual:** solo `updateCandidateStage` / `updateCandidateStageController` y `getCandidatesByPositionService` / `getCandidatesByPosition`. El resto de endpoints y el validador no están cubiertos por tests.

### Workflow automático (CI)

Se ha creado/actualizado **`.github/workflows/ci.yml`** para que:

1. Se dispare en **push** y **pull_request** a `main`.
2. En el job **Backend - Tests y build**:
   - haga checkout,
   - configure Node 20 y cache de npm,
   - instale dependencias con `npm ci`,
   - genere el cliente Prisma,
   - **ejecute los tests** (`npm test`),
   - **ejecute el build** (`npm run build`).

Si los tests o el build fallan, el workflow falla y no deberías desplegar. Para un **workflow de despliegue** puedes:

- Añadir un segundo job que dependa de `backend-test-and-build` y que haga el deploy (FTP, Docker, Azure, etc.), o
- Crear otro workflow que se ejecute solo cuando `ci.yml` haya pasado (por ejemplo con `workflow_run` o protecciones de rama).

Si indicas dónde quieres desplegar (Azure App Service, Docker, VM, etc.), se puede esbozar ese job o workflow de despliegue concreto.

---

**User**

El despliegue del BackEnd lo quiero hacer en Amazon AWS sobre una instancia EC2. Las secrets que tengo creadas en GitHub son:
AWS_ACCESS_ID
AWS_ACCESS_KEY
EC2_INSTANCE

El despliegue (trigger) lo quiero hacer cuando  "se haga push a una rama con un Pull Request abierto".

Lo que necesito que haga el pipeline es:
1. Pase unos tests de backend. Ya lo has hecho.
2. Genere el build del backend.
3. Despliegue el backend en un EC2 con las secrets que te he indicado.



---

**Cursor**


Creando el pipeline que ejecuta tests, build y despliegue en EC2, con trigger en push a una rama con PR abierto. Necesitamos una secret más para SSH: la clave privada (.pem) del EC2. Revisando el workflow actual y creando el flujo completo.



Creando el pipeline completo: actualizando el trigger y añadiendo el job de despliegue a EC2 por SSH. Para conectarnos por SSH hace falta la clave privada del EC2; la documentaremos como secret necesaria.



Añadiendo soporte opcional para el usuario SSH (p. ej. `ec2-user` en Amazon Linux) y documentando la secret que falta:



Creando un breve documento con la configuración necesaria en EC2 y la secret que falta:



Añadiendo una nota sobre el puerto de la aplicación en el README:



Resumen de lo que quedó configurado:

---

## 1. Trigger

El pipeline se ejecuta cuando:
- Se **abre un Pull Request**, o
- Se hace **push** a una rama que ya tiene un PR abierto (`synchronize`).

No se ejecuta en push directo a `main` sin PR.

---

## 2. Pasos del pipeline (en orden)

| Paso | Job | Qué hace |
|------|-----|----------|
| 1 | **Backend - Tests y build** | Checkout → Node 20 → `npm ci` → `npx prisma generate` → **`npm test`** → **`npm run build`** → subida del artefacto `backend-build`. |
| 2 | **Desplegar backend en EC2** | Solo si el anterior termina bien. Descarga el artefacto, se conecta por SSH al EC2, copia los archivos a `~/backend/`, ejecuta `npm ci --omit=dev`, `npx prisma generate`, y reinicia la app con **PM2** (`pm2 restart backend` o `pm2 start` la primera vez). |

---

## 3. Secrets que usa el workflow

- **`EC2_INSTANCE`** – Lo usamos como host SSH (IP o hostname del EC2). ✅ Ya lo tienes.
- **`EC2_SSH_PRIVATE_KEY`** – **Tienes que crearla.** Contenido completo del fichero `.pem` de la clave del EC2 (copiar/pegar todo, incluida la línea `-----BEGIN/END ...`). Sin esta secret no se puede conectar por SSH.
- **`EC2_SSH_USER`** (opcional) – Usuario SSH. Por defecto `ubuntu`. Si la AMI es Amazon Linux, créala con valor `ec2-user`.
- **`AWS_ACCESS_ID`** y **`AWS_ACCESS_KEY`** – No se usan en este workflow (el deploy es por SSH). Las dejamos documentadas por si más adelante añades pasos con AWS CLI.

---

## 4. Archivos tocados

- **`.github/workflows/ci.yml`** – Trigger en PR, job de tests+build con subida de artefacto y job de deploy a EC2 por SSH usando las secrets indicadas.
- **`.github/workflows/README-DEPLOY.md`** – Instrucciones de despliegue, secrets y preparación del EC2 (Node, PM2, `~/backend/`, puertos 22 y 3010).

---

## 5. Qué hacer en tu cuenta

1. **Añadir la secret que falta**  
   En el repo: **Settings → Secrets and variables → Actions** → New repository secret:
   - **Name:** `EC2_SSH_PRIVATE_KEY`  
   - **Value:** contenido completo del `.pem` del EC2.

2. **Preparar el EC2** (si no está ya):
   - Node.js 20.
   - `npm install -g pm2`.
   - Security Group: permitir SSH (22) desde GitHub (o desde internet si lo aceptas) y el puerto 3010 si vas a exponer la API.

Cuando hagas **push a una rama con un PR abierto**, el pipeline ejecutará tests, build y despliegue en EC2 usando `EC2_INSTANCE` y `EC2_SSH_PRIVATE_KEY` (y opcionalmente `EC2_SSH_USER`).

