# AUDITORÍA DE DOCUMENTACIÓN DEL PROYECTO

---

# EVALUACIÓN POR SECCIÓN

## SECCIÓN 1: README DE PROYECTO

| Aspecto | Detalle |
|---------|---------|
| **Estado General** | ⚠️ PARCIAL |
| **Ubicación** | `/README.md` |

### 📊 Descripción del Hallazgo

El README cumple bien con **arranque rápido inicial** pero **falla en robustez y completitud**. Es un documento que funciona para "happy path" (instalación sin problemas), pero no cubre "unhappy path" (problemas comunes, troubleshooting). 

La mayoría de devs nuevos necesitarían preguntar qué hacer si algo falla, o investigar cómo configurar puertos dinámicos. El documento es 60% apropiado, 40% incompleto.



### ✅ Hallazgos Positivos

**1. Estructura de monorepo clara y organizada**
- Documenta correctamente la jerarquía de carpetas
- Explica qué contiene cada directorio principal
- Menciona propósito de configuración de OpenSpec

**2. Instrucciones de arranque paso a paso y secuenciales**
- Backend: npm install → cp .env.example → generate:key → migration:run → npm run dev
- Frontend: npm install → cp .env.example → npm run dev
- Orden correcto sin saltos
- Apto para desarrollador sin experiencia previa

**3. Tabla de endpoints clara y concisa**
- Método HTTP visible
- Ruta completa
- Requisito de autenticación claro
- Descripción concisa

**4. Explicación del workflow OpenSpec**
- Menciona `/opsx:propose`, `/opsx:apply`, `/opsx:archive`
- Indica dónde vive la config (`openspec/config.yaml`)
- Nota que comandos se instalaron en `.claude/` y `.cursor/`

### ❌ Hallazgos Negativos

**1. SIN SECCIÓN DE TROUBLESHOOTING**
- No documenta qué hacer si: "puerto 3333 ya está en uso"
- No menciona: "migration failed", "database locked", "APP_KEY not found"
- Dev nuevo puede quedarse atascado sin solución

**Impacto**: Dev nuevo tarda horas diagnosticando problemas simples

**2. VITE_API_URL hardcodeado, no documentada configuración dinámica**
- README dice que conecta a `http://localhost:3333`
- No menciona que el backend puede cambiar de puerto
- No explica cómo crear `frontend/.env.local` con puerto dinámico
- El `.env.example` del frontend no aclara esto

**Impacto**: Integrador o dev nuevo lucha con CORS 404 sin entender por qué

**3. SIN VERIFICACIÓN POST-SETUP**
- No dice cómo saber que todo funcionó correctamente
- No menciona: "Abre http://localhost:5173 y regístrate"
- No menciona: "Mira que ves el dashboard"
- No menciona: "En terminal del backend, deberías ver logs de requests"

**Impacto**: Dev no sabe si instalación fue exitosa

**4. SIN INSTRUCCIONES DE DESPLIEGUE**
- ¿Cómo llevar a producción?
- ¿Qué pasos? (build, test, migrar BD)
- ¿Cómo servir frontend estático?
- ¿Configuración de variables de entorno en producción?

**Impacto**: Cuando llega hora de desplegar, no hay guía

**5. SIN DOCUMENTACIÓN DE REQUISITOS PRECISOS**
- Dice "Node.js 24 o superior" pero no explica por qué
- No menciona compatibilidad: ¿Node 22.x funciona?
- No documenta versiones exactas de npm

**Impacto**: Dev con Node 20.x podría intentar instalar y fallar

**6. SIN INFORMACIÓN DE CONFIGURACIÓN DEL .env**
- README menciona `node ace generate:key` pero:
  - No explica qué es APP_KEY
  - No explica qué otras variables pueden configurarse
  - No muestra ejemplo de `.env.example`
  - No menciona cómo cambiar el puerto o la BD

**Impacto**: Dev no entiende qué hace cada variable de entorno


---

## SECCIÓN 2: DESCRIPCIÓN DE LA ARQUITECTURA GENERAL

| Aspecto | Detalle |
|---------|---------|
| **Estado General** | ⚠️ PARCIAL |
| **Ubicación** | `CLAUDE.md`, `README.md` (mención) |


### 📊 Descripción del Hallazgo

La arquitectura **existe pero no está visibilizada**. El CLAUDE.md documenta "qué" (controllers aquí, validators aquí) pero no documenta "cómo" (cómo fluye un request, cómo interactúan las capas). 

Es suficiente para dev que ya conoce AdonisJS, pero **insuficiente para dev que viene de otro framework** (Django, Node/Express, etc.).


### ✅ Hallazgos Positivos

**1. Estructura de carpetas bien mapeada**
- CLAUDE.md documenta dónde vive cada componente
- Controllers, models, validators, transformers, middleware claros
- Convenciones de nombrado explícitas

**2. Stack técnico claramente definido**
```
Backend: AdonisJS 7 + TypeScript + Lucid + SQLite + VineJS + @adonisjs/auth
Frontend: React 19 + Vite + React Router + Tailwind v4 + shadcn/ui
```
- Cada capa tiene tecnología especificada
- Versiones mayorales definidas

**3. Convenciones de capas mencionadas**
- Lógica en controllers (no en routes)
- Validación con VineJS (no inline)
- Serialización con transformers (no modelos crudos)
- Imports con subpaths (no rutas relativas)

### ❌ Hallazgos Negativos

**1. SIN DIAGRAMA C4 (CONTEXTO, CONTENEDOR, COMPONENTE)**
- No hay diagrama de contexto (Frontend ↔ Backend ↔ BD)
- No hay diagrama de componentes (controllers, models, middleware)
- No hay visualización de arquitectura, solo texto

**2. SIN DIAGRAMA DE FLUJO DE DATOS END-TO-END**
- ¿Cómo fluye una solicitud de signup desde Frontend hasta BD?
- ¿Qué capas toca? (HTTP → Controller → ORM → DB)
- ¿Cómo vuelven los datos?

**3. SIN DIAGRAMA DE BASE DE DATOS (ER DIAGRAM)**
- ¿Qué tablas existen? (users, auth_access_tokens)
- ¿Qué relaciones? (FK tokenable_id → users.id, CASCADE delete)
- ¿Qué campos? (Hay que leer migraciones para entender)
- ¿Qué índices?

**4. SIN DOCUMENTACIÓN DE AUTENTICACIÓN FLOW**
- ¿Cómo funciona access token?
- ¿Cuándo expira? (30 días)
- ¿Cómo se revoca? (delete from auth_access_tokens)
- ¿Cómo se verifica en cada request?

**5. SIN DOCUMENTACIÓN DE INTEGRACIÓN FRONTEND-BACKEND**
- Frontend hace `fetch(${API_URL}/account/register, ...)`
- Qué es `API_URL`? (configurable por `.env` o `.env.local`)
- Qué headers se envían? (`Content-Type: application/json`, `Authorization: Bearer <token>`)
- Cómo se manejan errores? (fetch no rechaza con 4xx, hay que verificar res.ok)

**6. SIN DOCUMENTACIÓN DE MIDDLEWARE PIPELINE**
- ¿Qué middleware se ejecuta en qué orden?
- ¿Qué hace cada uno?
  - `container_bindings_middleware` — ¿Qué es esto? ¿Por qué existe?
  - `force_json_response_middleware` — ¿Por qué es importante?
  - `auth_middleware` — ¿Cuándo se ejecuta?



---

## SECCIÓN 3: DOCUMENTACIÓN DE LA API O ENDPOINTS

| Aspecto | Detalle |
|---------|---------|
| **Estado General** | ✅ COMPLETA |
| **Ubicación** | `/openspec/specs/authentication/spec.md`, `/openspec/specs/users/spec.md`, `/README.md` |

### 📊 Descripción del Hallazgo

API documentation es **excelente**. OpenSpec specs son detalladas, cubren happy path + error cases, formatos Gherkin facilitan testing. Swagger está configurado. 

**Única carencia**: endpoint `users/active` está prometido en spec pero no existe. Es conocido (hay nota), pero representa divergencia spec ↔ código.


### ✅ Hallazgos Positivos

**1. Especificaciones OpenSpec exhaustivas y bien estructuradas**

**authentication/spec.md** cubre:
- Registro (POST /account/register)
  - Requirements: email único, password 8-180 chars, fullName opcional
  - Scenarios: correcto, email duplicado, password corta, email inválido
  - Códigos HTTP: 201 Created, 422 Unprocessable Entity
  
- Login (POST /account/login)
  - Requirements: verificar credenciales, actualizar last_seen_at
  - Scenarios: correcto, credenciales inválidas, payload inválido
  - Códigos HTTP: 200 OK, 400 Bad Request, 422 Unprocessable Entity
  
- Logout (POST /account/logout)
  - Requirements: revoca token actual
  - Scenarios: autenticado, sin autenticación
  - Códigos HTTP: 200 OK, 401 Unauthorized
  
- Perfil (GET /account/profile)
  - Requirements: devuelve usuario autenticado
  - Scenarios: autenticado, sin autenticación
  - Códigos HTTP: 200 OK, 401 Unauthorized

**users/spec.md** cubre:
- Listado de usuarios (GET /users)
- Usuario por ID (GET /users/:id)
- Usuarios activos en 24h (GET /users/active) — PENDIENTE

Cada requirement tiene formato Gherkin-like:
```
#### Scenario: Registro correcto

- **WHEN** un visitante envía POST /api/v1/account/register con email no registrado y password válida
- **THEN** el sistema crea el usuario, emite un access token
- **AND** responde `201` con `{ user, token }` sin exponer el `password`
```

**2. Tabla de endpoints en README clara**
- Visible para alguien que no quiere leer specs
- Métodos, rutas, autenticación, descripción en una línea
- Fácil de consultar

**3. Swagger/OpenAPI configurado**
```typescript
const swaggerConfig: SwaggerOptions = {
  title: 'FlowSync API',
  version: '1.0.0',
  description: 'API de gestión de tareas FlowSync — AdonisJS 7',
  securitySchemes: {
    bearerAuth: {
      type: 'http',
      scheme: 'bearer',
      description: 'Token opaco AdonisJS: oat_xxxxxxxxxxxx'
    }
  },
}
```

- Documenta que hay Bearer auth
- Explica que token es opaco, prefijo oat_
- Swagger disponible en `/docs`

**4. Docstrings en controllers claros**
```typescript
/**
 * POST /account/register
 * Crea una cuenta nueva y devuelve el usuario + un access token.
 */
async store({ request, response }: HttpContext) { ... }
```

Cada controlador documenta: qué endpoint, qué hace, qué devuelve

### ❌ Hallazgos Negativos (Mínimos)

**1. DIVERGENCIA CONOCIDA: users/active está especificado pero no implementado**

Spec (`users/spec.md` líneas 51-77):
```
### Requirement: Listado de usuarios activos

El sistema SHALL exponer `GET /api/v1/users/active`, que devuelve los usuarios vistos
en las últimas 24 horas ...
```

Código (`users_controller.ts` líneas 24-31):
```typescript
/*
|----------------------------------------------------------------------
| NOTA PARA EL FORMADOR:
| El endpoint GET /api/v1/users/active se implementa EN VIVO durante 
| la demo de la Sesión 3. No lo pre-implementes aquí.
|----------------------------------------------------------------------
*/
```

**Endpoint promete, código no entrega.**

Si integrador intenta `GET /api/v1/users/active`, obtiene 404.


**2. Sin documentación de Swagger en README**
- Swagger está configurado pero no se menciona dónde acceder
- No hay link a `/docs` en README


**3. Sin documentación de formatos de respuesta con ejemplos reales**
- Spec documenta "estructura", pero no ejemplos JSON
- Integrador tiene que testear para ver formato exacto


---

## SECCIÓN 4: DOCSTRINGS Y COMENTARIOS SIGNIFICATIVOS EN CÓDIGO

| Aspecto | Detalle |
|---------|---------|
| **Estado General** | ⚠️ PARCIAL |

### 📊 Descripción del Hallazgo

Controllers y transformers están **bien documentados**. Modelo User está **severamente sub-documentado**. Falta contexto en validators y exception handler.

Calidad desigual: algunos archivos excelentes (TransformerController), otros genéricos (User model).


### ✅ Hallazgos Positivos

**1. Controllers bien documentados**
```typescript
/**
 * POST /account/register
 * Crea una cuenta nueva y devuelve el usuario + un access token.
 */
async store({ request, response }: HttpContext) { ... }
```
- TSDoc claro
- Qué endpoint, qué hace
- Una línea suficiente para contexto

✓ NewAccountsController  
✓ AccessTokensController (store + destroy)  
✓ ProfilesController  
✓ UsersController  
✓ HealthController

**2. Validators documentados (mínimamente)**
```typescript
/**
 * Valida el payload de registro de una nueva cuenta.
 */
export const signupValidator = vine.compile(...)

/**
 * Valida el payload de login.
 */
export const loginValidator = vine.compile(...)
```
Conciso pero útil.

**3. Transformers bien documentados**
```typescript
/**
 * Da forma a la representación pública de un usuario.
 * Centraliza la serialización para no exponer campos sensibles
 * y mantener una única fuente de verdad del shape de salida.
 */
export class UserTransformer { ... }
```
Excelente: explica **POR QUÉ** existe (centralizar, excluir password), no solo **QUÉ** hace.

**4. Middleware parcialmente documentado**
```typescript
/**
 * Auth middleware: protege rutas verificando el access token
 * en la cabecera Authorization: Bearer <token>.
 */
export default class AuthMiddleware { ... }

/**
 * Updating the "Accept" header to always accept "application/json" response
 * from the server. This will force the internals of the framework like
 * validator errors or auth errors to return a JSON response.
 */
export default class ForceJsonResponseMiddleware { ... }
```
Bien: explican qué hacen, por qué.

### ❌ Hallazgos Negativos

**1. MODELO USER SIN JSDoc EN PROPIEDADES**
```typescript
export default class User extends compose(BaseModel, AuthFinder) {
  @column({ isPrimary: true })
  declare id: number

  @column()
  declare fullName: string | null

  @column()
  declare email: string

  @column({ serializeAs: null })
  declare password: string

  @column.dateTime()
  declare lastSeenAt: DateTime | null

  @column.dateTime({ autoCreate: true })
  declare createdAt: DateTime

  @column.dateTime({ autoCreate: true, autoUpdate: true })
  declare updatedAt: DateTime

  static accessTokens = DbAccessTokensProvider.forModel(User, {...})
}
```

**Sin comentarios en ninguna propiedad.** Dev nuevo no entiende:
- ¿Qué significa `serializeAs: null` en password?
- ¿Por qué existe `lastSeenAt`?
- ¿Cuándo se actualiza?
- ¿Cuál es la relación entre User y accessTokens?

**Debería ser**:
```typescript
/**
 * Usuario de FlowSync.
 */
export default class User extends compose(BaseModel, AuthFinder) {
  /**
   * ID único del usuario (clave primaria).
   */
  @column({ isPrimary: true })
  declare id: number

  /**
   * Nombre completo. Opcional.
   */
  @column()
  declare fullName: string | null

  /**
   * Email del usuario. Único en la tabla.
   * Se usa para login y recuperación de cuenta.
   */
  @column()
  declare email: string

  /**
   * Contraseña hasheada con algoritmo scrypt.
   * `serializeAs: null` asegura que NUNCA se expone en respuestas JSON.
   * Esto es crítico para seguridad.
   */
  @column({ serializeAs: null })
  declare password: string

  /**
   * Timestamp de la última actividad del usuario (último login exitoso).
   * Se usa para endpoint GET /api/v1/users/active (usuarios en últimas 24h).
   * Es nullable: usuarios que nunca han iniciado sesión = null.
   */
  @column.dateTime()
  declare lastSeenAt: DateTime | null

  /**
   * Timestamp de creación de la cuenta.
   * Se completa automáticamente en inserción.
   */
  @column.dateTime({ autoCreate: true })
  declare createdAt: DateTime

  /**
   * Timestamp de última actualización.
   * Se completa en inserción y actualiza en modificación.
   */
  @column.dateTime({ autoCreate: true, autoUpdate: true })
  declare updatedAt: DateTime

  /**
   * Proveedor de access tokens AdonisJS.
   * Configura:
   * - Prefijo del token: oat_
   * - Expiración: 30 días
   * - Almacenamiento: tabla auth_access_tokens
   * - Tipo: 'auth_token'
   * 
   * Uso:
   *   const token = await User.accessTokens.create(user)
   *   await User.accessTokens.delete(user, token.identifier)
   */
  static accessTokens = DbAccessTokensProvider.forModel(User, {
    expiresIn: '30 days',
    prefix: 'oat_',
    table: 'auth_access_tokens',
    type: 'auth_token',
    tokenSecretLength: 40,
  })
}
```


**2. MIDDLEWARE SIN DOCUMENTACIÓN DE TIMING/SCOPE**

Está bien que `AuthMiddleware` explique qué hace, pero falta:
- ¿Cuándo se ejecuta? (global? por ruta?)
- ¿Qué pasa si token es inválido? (401 Unauthorized)
- ¿Qué pasa si token expira? (401 Unauthorized)
- ¿Cómo se obtiene el usuario en el controller? (`auth.getUserOrFail()`)

**3. EXCEPTION HANDLER SIN DOCUMENTACIÓN**
```typescript
export default class HttpExceptionHandler extends ExceptionHandler {
  protected debug = !app.inProduction

  async handle(error: unknown, ctx: HttpContext) {
    return super.handle(error, ctx)
  }

  async report(error: unknown, ctx: HttpContext) {
    return super.report(error, ctx)
  }
}
```

Genérico y sin información. No documenta:
- Qué errores maneja (ValidationException, AuthenticationException, etc.)
- Cómo se mapean a HTTP codes (422, 401, 500, etc.)
- Qué se loguea vs. qué se devuelve al cliente
- Cómo se envían errores a Sentry (si está configurado)


**4. SIN COMENTARIOS "POR QUÉ" EN VALIDACIÓN**

En `validators/auth.ts`:
```typescript
export const signupValidator = vine.compile(
  vine.object({
    fullName: vine.string().trim().minLength(2).maxLength(100).optional(),
    email: vine
      .string()
      .trim()
      .email()
      .normalizeEmail()
      .unique(async (db, value) => {
        const existing = await db.from('users').where('email', value).first()
        return !existing
      }),
    password: vine.string().minLength(8).maxLength(180),
  })
)
```

Código claro, pero faltan comentarios:
- ¿Por qué minLength(8) en password? (OWASP recomendación)
- ¿Por qué maxLength(180)? (Límite de BD)
- ¿Por qué normalizeEmail? (Estandarizar variantes de email)


---

## SECCIÓN 5: DECISIONES TÉCNICAS REGISTRADAS (ADRs)

| Aspecto | Detalle |
|---------|---------|
| **Estado General** | ❌ INEXISTENTE |

### 📊 Descripción del Hallazgo

**Cero ADRs.** Las decisiones técnicas existen en el código y configuración, pero no están **registradas, justificadas o explicadas.** El único documento que menciona decisiones es CLAUDE.md, pero sin contexto.

Es un proyecto joven (MVP), así que es normal que no haya mucho ADR. Pero cuando escalará, la falta de decisiones registradas será un problema.


### ❌ Hallazgos Negativos

**1. NO HAY UN SOLO ARCHITECTURE DECISION RECORD**

CLAUDE.md menciona decisiones, pero no las **justifica**:

**Decisión**: SQLite + better-sqlite3
- Documentado en: `CLAUDE.md` ("Lucid + SQLite (`better-sqlite3`)")
- Pero no explica: ¿Por qué SQLite y no PostgreSQL?
- Falta: Cuándo cambiar, ventajas/desventajas, trade-offs

**Decisión**: VineJS para validación
- Documentado en: `CLAUDE.md` ("Validación | VineJS")
- Pero no explica: ¿Por qué VineJS y no Zod?
- Falta: Alternativas consideradas, trade-offs, cuándo cambiar

**Decisión**: Access tokens (opacos) vs. JWT
- Documentado en: `CLAUDE.md` ("`@adonisjs/auth` · guard `api` (access tokens)")
- Pero no explica: ¿Por qué opaque tokens y no JWT?
- Falta: Implicaciones de seguridad, trade-offs

**Decisión**: scrypt para hashing
- Documentado en: `config/hash.ts` (`hash.use('scrypt')`)
- Pero no explica: ¿Por qué scrypt y no bcrypt/argon2?
- Falta: Comparación, cuándo cambiar

**Decisión**: React 19 + Vite
- Documentado en: `CLAUDE.md` ("React 19 + TypeScript + Vite")
- Pero no explica: ¿Por qué React 19 y no Vue/Svelte?
- Falta: Alternativas, trade-offs

**Decisión**: Subpath imports (#controllers/*, #models/*)
- Documentado en: `CLAUDE.md` ("Imports con subpath imports")
- Pero no explica: ¿Por qué subpath imports?
- Falta: Alternativas (rutas relativas vs. absolute), beneficios

**2. SIN DOCUMENTO DE DECISIONES REGISTRADAS FORMALMENTE**

No hay archivo tipo `docs/ADRs.md` o `docs/DECISIONS.md` con:
- Status (Accepted, Superseded, Rejected)
- Fecha de decisión
- Contexto (por qué se necesitaba una decisión)
- Alternativas consideradas y descartadas
- Consecuencias (positivas y negativas)

**3. SIN ROADMAP DE CAMBIOS FUTUROS**

Si alguien pregunta "¿Cuándo migramos a PostgreSQL?", no hay respuesta documentada.


---

## SECCIÓN 6: GUÍA OPERACIONAL (Despliegue, Troubleshooting, Monitoreo)

| Aspecto | Detalle |
|---------|---------|
| **Estado General** | ❌ INEXISTENTE |

### 📊 Descripción del Hallazgo

**Operaciones completamente ausentes.** No existe ni un documento sobre despliegue, troubleshooting, monitoreo o rollback.

El proyecto está en etapa MVP (desarrollo), así que es normal. Pero antes de llevar a producción, falta documentación operacional crítica.


### ❌ Hallazgos Negativos (Completos)

**1. SIN RUNBOOK DE DESPLIEGUE**
- ¿Cómo llevar a producción?
- ¿Build del frontend? (npm run build)
- ¿Dónde hostear frontend estático?
- ¿Configuración de variables de entorno en producción?
- ¿Migraciones en producción?
- ¿Cómo escalar horizontalmente?


**2. SIN TROUBLESHOOTING**
Problemas comunes sin documentación:
- "EADDRINUSE: address already in use :3333" — ¿Qué hago?
- "Error: SQLITE_CANTOPEN" — ¿Qué hago?
- "E_INVALID_CREDENTIALS" — ¿Por qué falla login?
- "Token expired" — ¿Por qué expiró tan rápido?
- "CORS error" — ¿Cómo configurar CORS para dominio real?
- "Migrations failed" — ¿Cómo recuperar?


**3. SIN DOCUMENTACIÓN DE MONITOREO**
- ¿Qué logs mirar?
- ¿Dónde están los logs? (stdout, archivo, Sentry?)
- ¿Qué métricas importan? (latencia, error rate, DB queries)
- ¿Cómo detectar problemas?
- ¿Cómo setear alertas?


**4. SIN DOCUMENTACIÓN DE VARIABLES DE ENTORNO**

`.env.example` existe pero:
```
TZ=UTC
PORT=3333
HOST=localhost
LOG_LEVEL=info
APP_KEY=
NODE_ENV=development
```

Falta:
- Qué es cada variable
- Qué valores son válidos
- Cómo generarlas (APP_KEY)
- Qué cambiar en producción
- Variables de Google Calendar API (cuando se implemente)
- Variables de PostgreSQL (cuando se use en prod)


**5. SIN HEALTHCHECK DOCUMENTADO**

Existe endpoint `/api/v1/health`, pero:
- ¿Se verifica que BD está OK?
- ¿Se verifica que migraciones corrieron?
- ¿Se chequea conexión a servicios externos?
- Cómo monitorear (cron job, herramienta externa)


**6. SIN INSTRUCCIONES DE SCALING**

Cuando el proyecto crece:
- ¿Cómo pasar de SQLite a PostgreSQL?
- ¿Cómo agregar replicas BD?
- ¿Cómo cachear tokens con Redis?
- ¿Load balancing?


**7. SIN ROLLBACK PROCEDURE**

Si deployment falla o causa incidente:
- ¿Cómo revertir a versión anterior?
- ¿Cómo revertir migraciones de BD?
- ¿Cuánto tiempo tarda?
- ¿Qué datos se pierden?


**8. SIN BACKUP STRATEGY**

- ¿Cómo se respaldan datos?
- ¿Cada cuánto?
- ¿Dónde se almacenan backups?
- ¿Cómo restaurar desde backup?
- ¿Tiempo de RTO/RPO?


---

## SECCIÓN 7: CONVENCIONES DE CÓDIGO DEL PROYECTO

| Aspecto | Detalle |
|---------|---------|
| **Estado General** | ✅ COMPLETA |
| **Ubicación** | `CLAUDE.md`, `backend/README.md` |

### 📊 Descripción del Hallazgo

Backend conventions están **excelentemente documentadas** en CLAUDE.md. Frontend conventions están **implícitas en el código pero no documentadas**.


### ✅ Hallazgos Positivos

**1. CLAUDE.md documenta backend convenciones claramente**
```
## Convenciones del backend

- Lógica **en controllers**, no en el archivo de rutas
- Validación de input **siempre** con un validator de VineJS
- Serialización de salida **siempre** vía `UserTransformer`
- Rutas bajo prefijo `/api/v1`
- Imports con subpath imports (`#controllers/*`, `#models/*`)
```


**2. CLAUDE.md tiene sección "No hacer"**
```
## No hacer

- No metas lógica de negocio en `start/routes.ts`
- No devuelvas modelos Lucid directamente en las respuestas
- No commitees `.env` ni `backend/tmp/db.sqlite3`
```

Explícita, evita anti-patterns comunes.

**3. backend/README.md resume convenciones**
```
## Convenciones

- La lógica vive en **controllers**, no en `start/routes.ts`
- Input validado **siempre** con VineJS; salida serializada **siempre** vía transformer
- Subpath imports
```

Resumen rápido para consulta.

**4. Código cumple las convenciones**
- Controllers: tienen lógica (User.create, accessTokens.create)
- Routes: puro cableado (`router.post(...)`)
- Validators: todo entra validado
- Transformers: toda salida pasa por transformer
- Imports: solo subpath en controllers

**5. backend/README.md documenta estructura de carpetas**
```
app/
├── controllers/   NewAccounts, AccessTokens, Profiles, Users, Health
├── models/        User
├── validators/    signup / login
├── transformers/  UserTransformer
└── middleware/    auth_middleware
```

Estructura visible sin tener que explorar directorios.

### ❌ Hallazgos Negativos

**1. SIN DOCUMENTACIÓN DE CONVENCIONES FRONTEND**

Frontend existe pero no está documentado:
- ¿Cómo se organizan componentes? (pages/ vs. components/)
- ¿Cómo se nombran archivos? (PascalCase para componentes?)
- ¿Cómo se estructuran estados? (useState vs. Context vs. Redux)
- ¿Error handling en frontend?
- ¿Estructura de servicios (authService)?

Mirando el código:
```
frontend/src/
├── components/       LoginForm, SignupForm, ProtectedRoute, ui/*
├── pages/           DashboardPage, LoginPage, SignupPage
├── services/        authService.ts
├── types/           auth.ts
├── App.tsx
└── main.tsx
```

Está lógico, pero no está **documentado formalmente**.


**2. SIN DOCUMENTACIÓN DE CONVENCIONES DE GIT/COMMITS**

openspec/config.yaml menciona "conventional commits", pero no hay doc sobre:
- Formato: `type(scope): description`
- Tipos válidos: feat, fix, docs, style, refactor, test, chore
- Scope: ¿"backend" vs. "auth" vs. otra estructura?
- Ejemplos


**3. SIN DOCUMENTACIÓN DE HTTP STATUS CODES ESPERADOS**

Tabla de qué código HTTP devuelve cada situación:
```
200 — OK (login exitoso)
201 — Created (usuario creado)
400 — Bad Request (credenciales inválidas)
401 — Unauthorized (sin token o token inválido)
404 — Not Found (usuario no existe)
422 — Unprocessable Entity (validación falló)
```


**4. SIN DOCUMENTACIÓN DE NAMING CONVENTIONS**

Qué convención para:
- Variables booleanas: `isLoading` vs. `loading`
- Event handlers: `handleSubmit` vs. `onSubmit`
- API methods: `getUser` vs. `fetchUser`
- Archivos: `user_service.ts` vs. `userService.ts`

Mirando el código, todo parece coherente, pero no está **documentado**.

---


## SECCIÓN 8: ESPECIFICACIÓN OPENSPEC Y TRAZABILIDAD CON EL CÓDIGO

| Aspecto | Detalle |
|---------|---------|
| **Estado General** | ⚠️ PARCIAL CON DIVERGENCIA |
| **Ubicación** | `/openspec/specs/authentication/spec.md`, `/openspec/specs/users/spec.md` |

### 📊 Descripción del Hallazgo

**Trazabilidad existe donde hay spec**, pero hay divergencias conocidas (users/active) y falta matriz centralizada.


### ✅ Hallazgos Positivos

**1. authentication/spec.md ↔ Código 100% sincronizado**

Spec define:
- Registro (POST /account/register) → NewAccountsController.store() ✓
- Login (POST /account/login) → AccessTokensController.store() ✓
- Logout (POST /account/logout) → AccessTokensController.destroy() ✓
- Perfil (GET /account/profile) → ProfilesController.show() ✓

Todos los endpoints existen, todos se comportan como especificado.

**2. users/spec.md (partial) ↔ Código (partial) — 66% sincronizado**

Spec define 3 requirements:
- Listado usuarios (GET /users) → UsersController.index() ✓
- Usuario por ID (GET /users/:id) → UsersController.show() ✓
- Usuarios activos 24h (GET /users/active) → **NO EXISTE** ✗

### ❌ Hallazgos Negativos

**1. DIVERGENCIA CONOCIDA: GET /api/v1/users/active**

**En spec** (`users/spec.md` líneas 51-77):
```
### Requirement: Listado de usuarios activos

El sistema SHALL exponer `GET /api/v1/users/active`, que devuelve los usuarios vistos
en las últimas 24 horas, calculado a partir del campo `last_seen_at`.

#### Scenario: Usuarios activos en las últimas 24h
- **WHEN** un usuario autenticado consulta `GET /api/v1/users/active`
- **THEN** el sistema responde `200` con `{ users }` que contiene solo los usuarios con `last_seen_at` dentro de las últimas 24 horas
- **AND** los ordena por `last_seen_at` descendente
```

**En código** (`users_controller.ts` líneas 24-31):
```typescript
/*
|----------------------------------------------------------------------
| NOTA PARA EL FORMADOR:
| El endpoint GET /api/v1/users/active (usuarios vistos en las
| últimas 24h) se implementa EN VIVO durante la demo de la Sesión 3
| aplicando el flujo Explore-Plan-Execute. No lo pre-implementes aquí.
|----------------------------------------------------------------------
*/
```

**Realidad**: GET /api/v1/users/active devuelve **404 Not Found**.

**Endpoint promete pero no existe.** Es conocido (hay nota), pero:
- Integrador intenta usar, obtiene 404
- No está claro si es temporal o nunca se implementará
- Spec necesita marcar como "In Progress" o "Pending"


**2. SIN MATRIZ DE TRAZABILIDAD CLARA**

No hay tabla centralizada mostrando:
- Feature en PRD
- Especificación en OpenSpec
- Código en repository
- Estado (✓ Done, ⏳ In Progress, ❌ Not Started)

**Impacto**: No está claro qué está hecho vs. pendiente

**3. PRD SIN TRAZABILIDAD A SPECS**

PRD menciona:
- §3.1 Autenticación
- §3.2 CRUD Tareas
- §3.3 Organización/Filtrado
- §3.5 Google Calendar

Pero no linkea a qué specs cubren cada sección. ¿Dónde está la spec de CRUD Tareas? (no existe, porque es post-MVP).

---

# RESUMEN

## Matriz de Puntuaciones por Sección

| # | Sección | Estado | Impacto |
|---|---------|--------|---------|
| 1 | README | ⚠️ Parcial | Onboarding lento |
| 2 | Arquitectura | ⚠️ Parcial | Comprensión lenta |
| 3 | API Docs | ✅ Completa | Mínimo |
| 4 | Docstrings | ⚠️ Parcial | Seguridad en riesgo |
| 5 | ADRs | ❌ Inexistente | Decisiones sin contexto |
| 6 | Operaciones | ❌ Inexistente | **BLOQUEA PRODUCCIÓN** |
| 7 | Convenciones | ✅ Completa | Código coherente |
| 8 | OpenSpec ↔ Código | ⚠️ Parcial | Divergencia conocida |


## Top 3 de Carencias CRÍTICAS

1. **❌ OPERACIONES — BLOQUEA DESPLIEGUE**
   - Sin runbook de despliegue
   - Sin troubleshooting
   - Sin monitoreo
   - Sin backup/disaster recovery
   - **Impacto**: Imposible llevar a producción sin estas guías

2. **❌ ADRs — SIN JUSTIFICACIÓN DE DECISIONES**
   - Por qué SQLite, VineJS, access tokens, React 19
   - Sin alternativas documentadas
   - Sin trade-offs explicados
   - **Impacto**: Decisiones se cuestionan, equipo pierde contexto

3. **⚠️ ARQUITECTURA — SIN VISUALIZACIÓN**
   - Sin diagrama C4
   - Sin ER diagram
   - Sin flujos end-to-end
   - **Impacto**: Dev nuevo tarda días entendiendo

## Top 3 de Fortalezas

1. **✅ API DOCUMENTATION — EXCELENTE**
   - OpenSpec specs detalladas
   - Swagger configurado
   - Controllers bien documentados
   - Scenarios Gherkin-like para testing

2. **✅ PRD PRODUCTO — EXCELENTE**
   - Visión clara y enfocada
   - Job to be done definido
   - Out of scope explícito
   - Riesgos identificados
   - Criterios de éxito medibles

3. **✅ CONVENCIONES DE CÓDIGO — SÓLIDO**
   - Backend documentado en CLAUDE.md
   - Estructura clara (controllers, validators, transformers)
   - Código cumple convenciones
   - "No hacer" documentado
