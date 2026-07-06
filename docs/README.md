# 📚 Documentación del Proyecto — Índice

> Documentación oficial de **FlowSync MVP** (Full-stack AdonisJS 7 + React 19)

---

## 📋 Archivos de Documentación

### 🔴 AUDITORÍA DE DOCUMENTACIÓN (Julio 2026)

**Evaluación integral de la calidad y completitud de la documentación del proyecto**

- **`AUDITORIA_DOCUMENTACION.md`** (⭐ Principal)
  - 11 secciones analizadas en profundidad
  - 1,943 líneas de análisis detallado
  - Hallazgos, impacto y recomendaciones para cada sección
  - Resumen ejecutivo con prioridades

---

## 📖 Documentación del Producto

- **`PRD.md`**
  - Product Requirements Document (FlowSync MVP)
  - Visión, requisitos funcionales, criterios de éxito
  - Riesgos y glosario

- **`README.md`** (En la raíz del proyecto)
  - Quick start para el desarrollo
  - Stack técnico y estructura
  - Endpoints API y OpenSpec workflow

---

## 🔧 Documentación Técnica (Por Crear)

**Basado en las recomendaciones de la auditoría:**

### 🔴 BLOQUEANTES

- [ ] **`OPERATIONS.md`**
  - Runbook de despliegue
  - Troubleshooting problemas comunes
  - Variables de entorno
  - Rollback procedure
  - Backup strategy
  - Monitoreo y alertas

- [ ] **`ADRS.md`** (Architecture Decision Records)
  - ADR-001: SQLite (dev) + PostgreSQL (prod)
  - ADR-002: Access tokens (opaque)
  - ADR-003: VineJS para validación
  - ADR-004 a ADR-008: Otras decisiones técnicas

### 🟡 IMPORTANTES

- [ ] **`ARCHITECTURE.md`**
  - Diagrama C4 (contexto, contenedor, componentes)
  - ER diagram (base de datos)
  - Flujo de datos end-to-end
  - Middleware pipeline

- [ ] **`DOCSTRINGS_GUIDE.md`**
  - JSDoc completo para modelo User
  - Documentación de excepciones
  - Guía de comentarios "por qué"

- [ ] **`FRONTEND_CONVENTIONS.md`** (o en CLAUDE.md)
  - Organización de carpetas (components/, pages/, services/)
  - Naming conventions (PascalCase vs. camelCase)
  - Estado management (useState, Context, localStorage)
  - Error handling
  - Event handlers (handle*)

- [ ] **`IMPLEMENTATION_STATUS.md`**
  - Matriz de trazabilidad PRD ↔ Specs ↔ Código
  - Qué está hecho vs. pendiente
  - Roadmap visible

### 🟢 NICE-TO-HAVE

- [ ] **`VERSIONS.md`**
  - Justificación de versiones (Node 24, React 19, etc.)
  - Alternativas consideradas
  - Soporte de navegadores
  - Política de upgrades
  - Matriz de compatibilidad

- [ ] **`GIT_CONVENTIONS.md`** (o en CLAUDE.md)
  - Formato de conventional commits
  - Types: feat, fix, docs, refactor, test, chore
  - Scope: backend, frontend, api, db, auth
  - Ejemplos

- [ ] **`POST_MVP_ROADMAP.md`**
  - Sesión 4: CRUD de tareas, filtrado, exportación CSV
  - Sesión 5: Sincronización Google Calendar
  - Post-MVP: Tareas compartidas, sincronización Outlook, notificaciones

---


---

## 📚 Documentación Existente

### En el Proyecto

| Archivo | Ubicación | Descripción |
|---------|-----------|-------------|
| CLAUDE.md | Raíz | Memoria del proyecto, convenciones backend |
| README.md | Raíz | Quick start, endpoints API |
| PRD.md | docs/ | Product Requirements Document |
| authentication/spec.md | openspec/specs/ | Especificación de autenticación |
| users/spec.md | openspec/specs/ | Especificación de usuarios |

### En el Código

- Controllers con TSDoc (bien documentados)
- Validators comentados brevemente
- Transformer documentado (explica por qué existe)
- Middleware documentado (parcial)
- Modelo User sin JSDoc ⚠️

---

## 🔗 Referencias Externas

- **OpenSpec**: `openspec/config.yaml`, `.claude/`, `.cursor/`
- **Swagger**: `http://localhost:3333/docs` (cuando backend está running)
- **GitHub**: Conventional commits, PR templates (futuros)

---
