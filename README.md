# Pixel — PIXELES

**Director creativo asistido por IA.** Producto de **PIXELES — Tecnología creativa y entretenimiento**
(«Creamos mundos»). Cada usuario tiene sus **Pixels**, y cada Pixel vive en un **Workspace** aislado:

- **Pixel Enterprise** — el director creativo de una marca. Estudia el ADN de la empresa (onboarding
  de 8 pasos, también desde documentos) y lo convierte en conocimiento estructurado, personalidad,
  estilo, criterio creativo y **un personaje 3D único** derivado del ADN. Luego organiza el trabajo de
  la marca: campañas, plan de contenido, proyectos, tareas y contenido.
- **Pixel Personal** — el director creativo de una persona. Onboarding personal → ADN personal →
  avatar → chat, más la organización del día y la semana.

Pixel es **conversación primero**: la entrada principal de cada Pixel es «¿Qué necesitas hacer?»
(PixelCommand). Pixel entiende la frase, usa lo que ya sabe, pregunta solo lo indispensable, propone y,
tras **una** confirmación, organiza los recursos. Los formularios existen como opción avanzada.

> Reglas de trabajo y principios de arquitectura: [`CLAUDE.md`](./CLAUDE.md).
> **Estado real, última etapa y siguiente paso: [`docs/PIXEL_ESTADO.md`](./docs/PIXEL_ESTADO.md).**

## Qué hace hoy

Todo lo siguiente está implementado y verificado con pruebas automáticas:

- **Workspaces** — N Pixels Enterprise (1 workspace = 1 empresa) y como máximo uno Personal; todo el
  contenido se aísla por workspace y Pixel nunca mezcla información entre ellos.
- **Onboarding y ADN** — 8 pasos para Enterprise (`BrandDNA`) y Personal (`PersonalDNA`). «Subir
  documentos» lee brochures, presentaciones, manuales y logos (PDF, Word, PowerPoint, texto, imágenes)
  y rellena lo que encuentra, **sin IA y sin costo** por defecto; con `ANTHROPIC_API_KEY` entiende
  además documentos libres y PDF escaneados.
- **Personaje 3D (Pixel Sculpt)** — cada concepto se esculpe en 3D con el motor propio de
  `packages/sculpt` (sin Blender, sin GPU, sin tokens): un `.glb` animable para la web, con respaldo a
  un avatar procedural, y renders de estudio. La boca se **sincroniza con el habla** de Pixel.
- **Chat con el ADN** — conversación contra el contexto real de la marca o la persona; sin ADN, Pixel
  no inventa datos.
- **PixelCommand (zero-entry)** — una frase → propuesta → una confirmación → recursos creados con los
  módulos existentes.
- **Operations** — proyectos, tareas y contenido, compartidos por los dos tipos de Pixel.
- **Campaign Manager** (Enterprise) — estrategia de campaña versionada desde el BrandDNA, con piezas
  que se convierten en proyectos o contenido.
- **Content Planner** — plan editorial para Personal y Enterprise (un solo modelo, la estrategia la
  decide el tipo de workspace).
- **Daily Director** — la dirección del día en el Inicio; propone, nunca modifica por su cuenta.
- **Brand Guardian** (Enterprise) — juicio creativo explicable contra el BrandDNA, con evidencia y
  recomendación; nunca modifica el recurso.
- **Creative Memory** — aprende las decisiones creativas de alto valor (preferencias, excepciones,
  patrones), siempre confirmadas; nunca reescribe el ADN.
- **Pixel Presence** — estados visibles de Pixel (escuchar, pensar, hablar, revisar), el Pixel Dock
  fuera del Inicio y la **voz** como otra entrada; todo degrada a texto si falla.
- **Pixel Action Foundation** — las acciones con efecto pasan por herramientas registradas,
  autorización determinista y verificación: Pixel solo dice «Creé…» con un resultado comprobado.
- **Google Calendar + Week Planner** (Personal) — «organízame la semana» lee el calendario real,
  propone un plan y lo guarda como eventos verificados. Integración opcional: sin configurar, Pixel lo
  dice y todo lo demás sigue funcionando.
- **Mi agenda** (Personal) — Hoy · Semana · Mes · Próximos, combinando compromisos de Google, bloques
  organizados por Pixel y lo que falta por organizar. Solo lectura; los cambios se hacen hablando con
  Pixel.
- **Manual de marca** — en cuanto existe el ADN, cada empresa ve su manual completo y lo descarga en
  PDF.
- **Entrada pública** — portada para visitantes, exploración y acceso como modal en la URL.

Fuera de alcance por ahora (hasta que se pida): generación de video, voz en tiempo real, clonación de
voz, campañas automáticas completas, facturación, planes SaaS y analytics avanzados.

## Requisitos

- Node.js **22.12 o superior** (`nvm use` lee `.nvmrc`).
- npm 10+.
- MongoDB 6+ local, o un clúster de MongoDB Atlas.

## Puesta en marcha local

```bash
# 1. Dependencias de todo el monorepo
npm install

# 2. Variables de entorno
cp apps/api/.env.example apps/api/.env
cp apps/web/.env.example apps/web/.env

# 3. MongoDB (elige una opción)
#    a) Local instalado:  mkdir -p ~/pixel-mongo && mongod --dbpath ~/pixel-mongo   (o el servicio del sistema)
#    b) Docker:           docker run -d --name pixel-mongo -p 27017:27017 mongo:7
#    c) Atlas:            pon la URI mongodb+srv://... en apps/api/.env

# 4. Desarrollo: contracts y sculpt (watch) + API + web
npm run dev
```

- Web: http://localhost:5173 (crea una cuenta en `/register`)
- API: http://localhost:4000/api/health (también desde la web vía proxy en `/api/health`)

> ⚠️ `apps/api/.env.example` trae `JWT_SECRET=` y `AI_PROVIDER=` **vacíos**, y una variable vacía no
> valida: si copias el archivo sin tocarlo, la API (y `migrate:workspaces`) no arranca con «Variables
> de entorno inválidas». Da un valor a `JWT_SECRET` (≥ 32 caracteres) y borra la línea `AI_PROVIDER=`
> (o ponle `demo` o `anthropic`). Genera el secreto con:
> `node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"`. Ver
> [`docs/PIXEL_ESTADO.md`](./docs/PIXEL_ESTADO.md) §11.

**IA**: sin `ANTHROPIC_API_KEY` y sin `AI_PROVIDER`, Pixel responde en **modo demo** (reglas locales a
partir del ADN, sin modelo de lenguaje). Para respuestas reales con Claude, añade `ANTHROPIC_API_KEY`
en `apps/api/.env` y no fijes `AI_PROVIDER=demo` (opcional `AI_MODEL`, por defecto `claude-opus-5-5`).

**Zona horaria**: `DEFAULT_TIMEZONE` (IANA, por defecto `America/Bogota`) define el «hoy» de los Pixels
que aún no tienen una propia.

**Personaje 3D**: pruébalo sin levantar nada con `npm run avatar:demo`. Detalles en
[`docs/AVATAR-3D.md`](./docs/AVATAR-3D.md).

La API arranca aunque MongoDB no esté disponible: `/api/health` responde `503` con
`"status": "degraded"` y reintenta la conexión cada 5 s. El header de la web muestra ese estado.

## Scripts

| Comando | Qué hace |
|---|---|
| `npm run dev` | Compila contracts y sculpt (watch) y levanta API (`tsx watch`) y web (Vite) |
| `npm run typecheck` | TypeScript en todos los workspaces |
| `npm run lint` | ESLint |
| `npm run test` | Vitest en contracts, API y web. La API levanta un MongoDB efímero (mongodb-memory-server): el binario se descarga en `npm install`, o en la primera ejecución si aquella falló. Sin red: `MONGOMS_SYSTEM_BINARY=/ruta/a/mongod` o `MONGODB_URI_TEST=<uri>` (`docs/PIXEL_ESTADO.md` §15) |
| `npm run build` | Build de producción: contracts → sculpt → api → web |
| `npm run avatar:demo` | Esculpe en 3D los personajes de las marcas de demostración (`-- cafe` para una sola) |
| `npm run format` | Prettier |
| `npm run migrate:workspaces` | Migra empresas anteriores a los workspaces (`-- --dry-run` para simular). Ver `docs/WORKSPACE-MIGRATION.md` |
| `npm run migrate:content-plans` | Asigna `contextType` a los planes de contenido anteriores al Prompt 14 (también corre al arrancar la API) |
| `npm run migrate:creative-memories` | Marca como `legacy` las memorias anteriores al Prompt 16 (también corre al arrancar la API) |
| `npm run start -w @pixel/api` | API compilada (`dist/`) tras `npm run build` |

## Estructura

```
apps/web            React + Vite + TypeScript + Tailwind + React Three Fiber (shell y pantallas)
apps/api            Express + Mongoose + Zod (módulos de dominio)
packages/contracts  Schemas Zod y tipos compartidos (sin Mongoose ni React)
packages/sculpt     Pixel Sculpt: modelado 3D del personaje, glTF y renders por software
docs/               Estado real (PIXEL_ESTADO), MVP, arquitectura, entidades, backlog y una guía por módulo
```

Módulos de la API (`apps/api/src/modules/`): `health`, `auth`, `workspaces`, `companies`, `brand-dna`,
`personal`, `avatars`, `conversations`, `creative-memory`, `operations`, `content-plans`,
`daily-director`, `campaigns`, `pixel-command`, `guardian`, `calendar` y `actions` (este último sin
rutas: herramientas, política, snapshot y ejecutor que usa PixelCommand).

## Stack

- **Web**: React, Vite, TypeScript, Tailwind CSS, React Three Fiber, Drei.
- **API**: Node.js, Express, TypeScript, MongoDB, Mongoose, Zod.
- **Contracts**: schemas Zod y tipos compartidos, consumidos compilados.
- **Sculpt**: motor 3D propio en TypeScript, sin dependencias (campos de distancia, malla, glTF,
  renders por software), ejecutado dentro de la API en un `worker_thread`.
- **IA encapsulada**: solo `apps/api/src/ai/` importa el SDK; el resto usa la interfaz `AIProvider`.
  Proveedores: `AnthropicProvider` y `DemoProvider` (determinista, para desarrollo y pruebas).
- Tooling: npm workspaces, ESLint, Prettier, Vitest.

## Documentación

- [`CLAUDE.md`](./CLAUDE.md) — reglas de trabajo y principios arquitectónicos.
- [`docs/PIXEL_ESTADO.md`](./docs/PIXEL_ESTADO.md) — estado real del proyecto, decisiones y siguiente paso.
- [`docs/MVP.md`](./docs/MVP.md) — alcance, flujo completo y criterios de éxito.
- [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) — arquitectura, capa de IA, API, seguridad, riesgos.
- [`docs/ENTITIES.md`](./docs/ENTITIES.md) — entidades y reglas de aislamiento.
- [`docs/BACKLOG.md`](./docs/BACKLOG.md) — backlog técnico por etapas.
- [`docs/WORKSPACES.md`](./docs/WORKSPACES.md) · [`docs/PERSONAL.md`](./docs/PERSONAL.md) — Workspaces Enterprise y Personal.
- [`docs/OPERATIONS.md`](./docs/OPERATIONS.md) · [`docs/ENTERPRISE-OPERATIONS.md`](./docs/ENTERPRISE-OPERATIONS.md) — Operations compartidas.
- [`docs/CAMPAIGNS.md`](./docs/CAMPAIGNS.md) — Campaign Manager (Enterprise).
- [`docs/CONTENT-PLANNER.md`](./docs/CONTENT-PLANNER.md) · [`docs/ENTERPRISE-CONTENT.md`](./docs/ENTERPRISE-CONTENT.md) — Content Planner.
- [`docs/DAILY-DIRECTOR.md`](./docs/DAILY-DIRECTOR.md) — Daily Director.
- [`docs/PIXEL-COMMAND.md`](./docs/PIXEL-COMMAND.md) — PixelCommand (zero-entry).
- [`docs/BRAND-GUARDIAN.md`](./docs/BRAND-GUARDIAN.md) — Brand Guardian (Enterprise).
- [`docs/CREATIVE-MEMORY.md`](./docs/CREATIVE-MEMORY.md) — Creative Memory.
- [`docs/PIXEL-PRESENCE.md`](./docs/PIXEL-PRESENCE.md) — Pixel Presence (estados, avatar, voz, Dock).
- [`docs/PIXEL-ACTIONS.md`](./docs/PIXEL-ACTIONS.md) · [`docs/PIXEL-TOOLS.md`](./docs/PIXEL-TOOLS.md) — acciones verificadas y herramientas.
- [`docs/GOOGLE-CALENDAR.md`](./docs/GOOGLE-CALENDAR.md) · [`docs/PERSONAL-WEEK-PLANNER.md`](./docs/PERSONAL-WEEK-PLANNER.md) · [`docs/PERSONAL-AGENDA.md`](./docs/PERSONAL-AGENDA.md) — tiempo del Pixel Personal.
- [`docs/AVATAR-3D.md`](./docs/AVATAR-3D.md) · [`docs/AVATAR-ASSET-CONTRACT.md`](./docs/AVATAR-ASSET-CONTRACT.md) — producción 3D del personaje.
- [`docs/WORKSPACE-MIGRATION.md`](./docs/WORKSPACE-MIGRATION.md) — migración Company → Workspace.
