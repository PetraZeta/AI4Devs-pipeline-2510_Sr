# Registro de prompts – Pipeline Backend (GitHub Actions + EC2)

## Prompt 1 (inicial)

**Fecha:** 2025-02-10

**Texto del prompt:**

> Eres un experto desarrollador full stack.
> Analiza el proyecto para entender su contexto y el archivo @README.md ayudara a entenderlo mejor.
> Tu objetivo en este proyecto es la creación de un pipeline en GitHub Actions que nos permitirá pasar unos tests de backend, generar un build y desplegar el backend en un EC2. El pipeline se disparará con un push a una rama con un Pull Request abierto.
>
> Tu misión en este ejercicio es crear un pipeline en GitHub Actions que, tras el trigger "push a una rama con un Pull Request abierto", siga los siguientes pasos:
> 1. Tests de backend.
> 2. Generación del build del backend.
> 3. Despliegue del backend en EC2.
>
> Simula con datos mock y servidor lo que consideres necesario.
> Genera un plan paso a paso para llevar a cabo el objetivo.
> Haz las preguntas que necesites aclarar.
> Registra este prompt y los siguientes en un archivo llamado promptsCL.md en el proyecto.

---


## Prompt 2 (aclaraciones)

**Fecha:** 2025-02-10

**Texto del prompt (respuestas del usuario):**

> 1 confirmo  
> 2 usar siempre ec2-user  
> 3 usa el nombre backend  
> 4 no debe tocar variables de DB  
> 5 Simula lo necesario para ejecutar el objetivo.

**Decisiones registradas:**

| Pregunta | Decisión |
|----------|----------|
| 1. Clave SSH | Confirmado: usar secreto `EC2_SSH_PRIVATE_KEY` con el contenido completo del `.pem`. |
| 2. Usuario en EC2 | Siempre `ec2-user`. Ruta de despliegue: `/home/ec2-user/backend`. |
| 3. PM2 | Nombre del proceso: `backend` (`pm2 restart backend` o `pm2 start ... --name backend`). |
| 4. Variables de DB | El pipeline **no** modifica ni inyecta variables de base de datos. El `.env` con `DATABASE_URL` (y el resto) se gestiona solo en la instancia EC2. |
| 5. Simulación | Simular solo lo necesario: tests con mocks de Prisma (sin DB real en CI); despliegue real cuando existan los secretos; si no hay secretos, se omite el deploy sin fallar. No se usan credenciales AWS en el workflow (despliegue únicamente por SSH). |

---

## Prompt 3

**Fecha:** 2025-02-10

**Texto del prompt:**

> Ejecuta los test para comprobar el buen funcionamiento

**Qué se hizo:** Se ejecutó `npm test` en `backend/`. Los tests fallaban porque Jest estaba ejecutando también los archivos compilados en `dist/**/*.test.js`, que no usan mocks y intentaban conectar a la base de datos. Se actualizó `backend/jest.config.js` añadiendo `testMatch: ['**/src/**/*.test.ts']` y `testPathIgnorePatterns: ['/node_modules/', '/dist/']` para ejecutar solo los tests de `src/`. Tras el cambio, los 4 test suites pasan correctamente.

---

## Prompt 4

**Fecha:** 2025-02-10

**Texto del prompt:**

> muestrame el Pipeline

**Qué se hizo:** Se mostró el contenido completo de `.github/workflows/ci.yml` y un resumen del flujo del pipeline (trigger, jobs test → build → deploy, secretos necesarios).

---

## Prompt 5

**Fecha:** 2025-02-10

**Texto del prompt:**

> registra mis ultimos prompts

**Qué se hizo:** Se registraron en este archivo los prompts 3, 4 y 5 (tests, mostrar pipeline, registrar últimos prompts).

---

## Próximos prompts

*(Se irán añadiendo aquí los siguientes prompts y las respuestas o decisiones tomadas.)*
