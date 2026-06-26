# 🏘️ Mjaldunate Propiedades

**Plataforma integral de gestión de bienes raíces con IA, CRM y Portal de Clientes.**

[![GitHub](https://img.shields.io/badge/GitHub-mjaldunatepropiedades--source-blue)](https://github.com/mjaldunatepropiedades-source/Mjaldunate-propiedades-)
[![Status](https://img.shields.io/badge/Status-🚀%20En%20desarrollo-yellow)]()
[![Fase](https://img.shields.io/badge/Fase-1%20%2F%2012-green)]()

---

## 📚 Documentación Principal

> **IMPORTANTE**: Lee primero el [PROJECT_BLUEPRINT.md](./PROJECT_BLUEPRINT.md) para entender la arquitectura, reglas y roadmap.

- **[PROJECT_BLUEPRINT.md](./PROJECT_BLUEPRINT.md)** - Fuente de verdad del proyecto
- **[ARCHITECTURE.md](./docs/ARCHITECTURE.md)** - Decisiones arquitectónicas (por crear)
- **[DATABASE.md](./docs/DATABASE.md)** - Diseño de base de datos (por crear)
- **[API.md](./docs/API.md)** - Documentación de API (por crear)
- **[DEPLOYMENT.md](./docs/DEPLOYMENT.md)** - Guía de deploy (por crear)

---

## 🎯 Características Principales

### ✅ Implementadas
- Estructura base del proyecto
- Documentación arquitectónica

### 🚧 En Desarrollo (FASE 1)
- Setup monorepo
- Configuración Next.js
- Configuración Express
- Docker compose

### 📋 Planeadas
- Autenticación y roles
- CRM completo
- Panel administrativo
- IA y machine learning
- Portales de cliente y agente

---

## 🚀 Inicio Rápido

### Prerrequisitos

- **Node.js** >= 18.0.0
- **pnpm** >= 8.0.0 ([instalar](https://pnpm.io/installation))
- **Docker** >= 20.0.0
- **Git**

### Instalación

```bash
# 1. Clonar repositorio
git clone https://github.com/mjaldunatepropiedades-source/Mjaldunate-propiedades-.git
cd Mjaldunate-propiedades-

# 2. Instalar dependencias
pnpm install

# 3. Configurar variables de entorno
cp .env.example .env.local

# 4. Iniciar contenedores (Base de datos, Redis, etc.)
docker-compose up -d

# 5. Ejecutar migraciones (cuando existan)
pnpm db:migrate

# 6. Iniciar desarrollo
pnpm dev
```

### Acceder a la Aplicación

- **Frontend**: http://localhost:3000
- **Backend API**: http://localhost:3001
- **Database**: localhost:5432
- **Swagger API Docs**: http://localhost:3001/api/docs

---

## 📁 Estructura del Proyecto

```
Mjaldunate-propiedades-/
├── apps/
│   ├── web/                    # Frontend Next.js
│   └── api/                    # Backend Express
├── packages/
│   ├── types/                  # Types compartidos
│   ├── utils/                  # Utilidades compartidas
│   └── constants/              # Constantes compartidas
├── docs/                       # Documentación
├── .github/
│   └── workflows/              # GitHub Actions
├── PROJECT_BLUEPRINT.md        # ⭐ FUENTE DE VERDAD
├── .env.example
├── docker-compose.yml
├── pnpm-workspace.yaml
└── README.md
```

---

## 🛠️ Comandos Disponibles

```bash
# Desarrollo
pnpm dev                    # Inicia todos los servidores

# Específico por app
pnpm --filter=web dev      # Solo frontend
pnpm --filter=api dev      # Solo backend

# Construcción
pnpm build                 # Compila todo
pnpm --filter=web build    # Compila solo web

# Testing
pnpm test                  # Tests de todo
pnpm test:watch           # Tests en modo watch
pnpm test:coverage        # Coverage report

# Linting
pnpm lint                 # ESLint
pnpm format              # Prettier
pnpm type-check          # TypeScript

# Base de datos
pnpm db:migrate           # Ejecutar migraciones
pnpm db:seed              # Datos de prueba
pnpm db:reset             # Reset completo

# Docker
docker-compose up -d      # Inicia servicios
docker-compose down       # Detiene servicios
docker-compose logs -f    # Ver logs
```

---

## 🏗️ Stack Tecnológico

### Frontend
- **Next.js 14** - React framework
- **TypeScript** - Type safety
- **TailwindCSS** - Styling
- **Shadcn/ui** - Component library
- **Redux Toolkit** - State management
- **React Query** - Server state
- **Zod** - Validación

### Backend
- **Node.js** - Runtime
- **Express** - Web framework
- **TypeScript** - Type safety
- **PostgreSQL** - Base de datos
- **Prisma** - ORM
- **JWT** - Autenticación
- **Zod** - Validación

### DevOps
- **Docker** - Containerización
- **GitHub Actions** - CI/CD
- **Vercel** - Frontend deployment
- **AWS/Railway** - Backend deployment

---

## 📋 Reglas de Desarrollo

### 🚫 Prohibido
- ❌ Improvisar código sin planificación
- ❌ Cambiar arquitectura sin documentar
- ❌ Crear componentes duplicados
- ❌ Repetir código
- ❌ Usar `any` type
- ❌ Commitear sin linting
- ❌ Olvidar tests

### ✅ Obligatorio
- ✅ Tipado estricto (TypeScript)
- ✅ Documentar código (JSDoc)
- ✅ Tests (>80% coverage)
- ✅ Clean Architecture
- ✅ SOLID principles
- ✅ Conventional Commits
- ✅ Code Review antes de merge
- ✅ Responsivo mobile-first

**→ Ver [PROJECT_BLUEPRINT.md](./PROJECT_BLUEPRINT.md) para detalles completos**

---

## 🔄 Git Workflow

### Conventional Commits
```bash
git commit -m "feat: agregar login"
git commit -m "fix: corregir validación"
git commit -m "docs: actualizar API docs"
git commit -m "refactor: reorganizar componentes"
git commit -m "test: agregar tests de auth"
```

### Branch Strategy
```
main (production)
  └── develop (staging)
      ├── feature/auth
      ├── feature/crm
      ├── fix/bug-login
      └── ...
```

---

## 🧪 Testing

```bash
# Unitarios
pnpm test --watch

# Cobertura
pnpm test:coverage

# E2E (Cypress)
pnpm e2e:open
pnpm e2e:run

# Requisitos mínimos
- Coverage > 80%
- Todos los tests pasan
- 0 warnings
```

---

## 📊 Monitoreo de Calidad

### ESLint & Prettier
```bash
pnpm lint        # Ver errores
pnpm lint:fix    # Corregir
pnpm format      # Prettier
```

### TypeScript
```bash
pnpm type-check  # Verificar tipos
```

### Performance
```bash
pnpm build
# Verificar tamaño en .next/static/
# Objetivo: Lighthouse > 90
```

---

## 🔐 Seguridad

- ✅ Validación de inputs con Zod
- ✅ Protección CSRF
- ✅ Rate limiting
- ✅ SQL injection prevention (Prisma)
- ✅ XSS protection
- ✅ Secrets en .env (nunca en repo)
- ✅ RLS en base de datos
- ✅ Audit logs

**Checklist de seguridad antes de deploy**:
- [ ] Sin tokens en código
- [ ] Validación completa de inputs
- [ ] HTTPS en producción
- [ ] Secrets en variables de entorno
- [ ] Security headers configurados
- [ ] Rate limiting activo

---

## 📈 Métricas del Proyecto

### Estado Actual (FASE 1)
| Métrica | Target | Actual |
|---------|--------|--------|
| Cobertura Tests | >80% | - |
| Lighthouse | >90 | - |
| TypeScript | strict | ✅ |
| ESLint | 0 errores | ✅ |
| Documentación | 100% | 30% |

---

## 🤝 Contribuir

1. **Lee** [PROJECT_BLUEPRINT.md](./PROJECT_BLUEPRINT.md)
2. **Crea rama** desde `develop`
3. **Desarrolla** siguiendo las reglas
4. **Testa** tu código (>80% coverage)
5. **Haz commit** con Conventional Commits
6. **Abre PR** con descripción clara
7. **Code Review** (mínimo 1 aprobación)
8. **Merge** a develop, después a main

---

## 📞 Soporte

- 🐛 **Bugs**: [Issues](https://github.com/mjaldunatepropiedades-source/Mjaldunate-propiedades-/issues)
- 💬 **Preguntas**: [Discussions](https://github.com/mjaldunatepropiedades-source/Mjaldunate-propiedades-/discussions)
- 📧 **Contacto**: mjaldunatepropiedades@gmail.com

---

## 📄 Licencia

Este proyecto es privado. Todos los derechos reservados © 2026 Mjaldunate Propiedades.

---

## 🗺️ Roadmap

| Fase | Nombre | Duración | Estado |
|------|--------|----------|--------|
| 1 | Arquitectura | 1 sem | ⚙️ EN CURSO |
| 2 | Base de Datos | 2 sem | 📋 Planeada |
| 3 | Autenticación | 2 sem | 📋 Planeada |
| 4 | Landing Premium | 2 sem | 📋 Planeada |
| 5 | Propiedades | 3 sem | 📋 Planeada |
| 6 | CRM | 3 sem | 📋 Planeada |
| 7 | Admin Panel | 2 sem | 📋 Planeada |
| 8 | CMS | 2 sem | 📋 Planeada |
| 9 | Portal Cliente | 2 sem | 📋 Planeada |
| 10 | Portal Agente | 2 sem | 📋 Planeada |
| 11 | IA | 3 sem | 📋 Planeada |
| 12 | Optimización | 2 sem | 📋 Planeada |

**Total**: ~28 semanas (~7 meses)

---

## 📝 Changelog

Ver [CHANGELOG.md](./CHANGELOG.md) para historial de cambios.

---

**Última actualización**: 2026-06-26  
**Versión**: 0.1.0 (FASE 1 - Arquitectura)
