# 🏗️ PROJECT BLUEPRINT - Mjaldunate Propiedades

**Última actualización:** 2026-06-26  
**Estado:** FASE 1 - Arquitectura  
**Versión:** 1.0

---

## 📋 Tabla de Contenidos

1. [Visión del Producto](#visión-del-producto)
2. [Objetivos del Negocio](#objetivos-del-negocio)
3. [Arquitectura Técnica](#arquitectura-técnica)
4. [Reglas de Desarrollo](#reglas-de-desarrollo)
5. [Convenciones de Código](#convenciones-de-código)
6. [Roadmap por Fases](#roadmap-por-fases)
7. [Definición de Módulos](#definición-de-módulos)
8. [Criterios de Aceptación](#criterios-de-aceptación)

---

## 🎯 Visión del Producto

**Mjaldunate Propiedades** es una plataforma integral de gestión de bienes raíces que combina:

- **Portal Premium** para búsqueda y visualización de propiedades
- **CRM Avanzado** para gestión de clientes y leads
- **Panel Administrativo** para control operacional
- **Portal de Clientes** para seguimiento de compras
- **Portal de Agentes** para gestión de negocios
- **Sistema de IA** para valuaciones, comparadores y recomendaciones
- **CMS integrado** para marketing y contenido

### Usuarios Objetivo

1. **Administradores**: Control total del sistema
2. **Agentes Inmobiliarios**: Gestión de propiedades y clientes
3. **Clientes**: Búsqueda de propiedades y seguimiento de compras

---

## 💼 Objetivos del Negocio

### Corto Plazo (Mes 1-2)
- [ ] Arquitectura sólida y documentada
- [ ] Base de datos normalizada y escalable
- [ ] Sistema de autenticación seguro
- [ ] Landing premium funcional

### Mediano Plazo (Mes 3-6)
- [ ] CRUD de propiedades completo
- [ ] CRM básico operacional
- [ ] Panel administrativo funcional
- [ ] Portales de clientes y agentes

### Largo Plazo (Mes 7-12)
- [ ] Integración de IA
- [ ] Optimización SEO y performance
- [ ] Testing automatizado
- [ ] Deploy en producción

---

## 🏗️ Arquitectura Técnica

### Stack Tecnológico

```
Frontend:
  - Next.js 14+ (React, TypeScript)
  - TailwindCSS + Shadcn/ui
  - Redux Toolkit (estado global)
  - React Query (datos)
  - Zod (validación)

Backend:
  - Node.js + Express
  - TypeScript
  - PostgreSQL 15+
  - Prisma ORM

Autenticación:
  - NextAuth.js v5
  - JWT
  - OAuth 2.0

DevOps:
  - Docker
  - GitHub Actions
  - Vercel (Frontend)
  - AWS/Railway (Backend)

Testing:
  - Jest
  - React Testing Library
  - Cypress (E2E)

Herramientas:
  - ESLint + Prettier
  - Husky (git hooks)
  - Git Conventional Commits
```

### Principios Arquitectónicos

1. **Clean Architecture**: Separación clara entre capas
2. **SOLID**: Principios SOLID en cada módulo
3. **DDD**: Domain-Driven Design donde sea aplicable
4. **Escalabilidad**: Preparado para millones de operaciones
5. **Seguridad**: Protección de datos sensibles
6. **Mantenibilidad**: Código limpio y bien documentado

### Estructura de Carpetas

```
├── apps/
│   ├── web/                    # Frontend Next.js
│   │   ├── src/
│   │   │   ├── app/           # Rutas y layouts (App Router)
│   │   │   ├── components/    # Componentes reutilizables
│   │   │   ├── pages/         # Páginas especiales
│   │   │   ├── hooks/         # Custom hooks
│   │   │   ├── store/         # Redux store
│   │   │   ├── services/      # Llamadas a API
│   │   │   ├── utils/         # Utilidades
│   │   │   ├── types/         # TypeScript types
│   │   │   ├── constants/     # Constantes
│   │   │   └── middleware/    # Middlewares
│   │   └── public/            # Archivos estáticos
│   │
│   └── api/                    # Backend Express
│       ├── src/
│       │   ├── controllers/    # Lógica de rutas
│       │   ├── services/       # Lógica de negocio
│       │   ├── repositories/   # Acceso a datos
│       │   ├── middleware/     # Middlewares (auth, error)
│       │   ├── routes/         # Definición de rutas
│       │   ├── utils/          # Utilidades
│       │   ├── types/          # TypeScript types
│       │   ├── constants/      # Constantes
│       │   ├── validators/     # Validación (Zod)
│       │   └── config/         # Configuración
│       ├── prisma/
│       │   ├── schema.prisma   # Definición BD
│       │   └── migrations/     # Migraciones
│       └── tests/              # Tests
│
├── packages/                   # Código compartido
│   ├── types/                 # Types compartidos
│   ├── utils/                 # Utilidades compartidas
│   └── constants/             # Constantes compartidas
│
├── docs/                       # Documentación
│   ├── API.md
│   ├── DATABASE.md
│   ├── ARCHITECTURE.md
│   └── DEPLOYMENT.md
│
├── PROJECT_BLUEPRINT.md        # Este archivo
├── .github/
│   └── workflows/              # GitHub Actions
├── docker-compose.yml
├── .env.example
└── README.md
```

---

## ⚙️ Reglas de Desarrollo

### Obligatorias

- ❌ **No improvises**: Todo debe estar planificado en issues
- ❌ **No cambies arquitectura sin justificar**: Documentar decisiones
- ❌ **No crees componentes duplicados**: Reutilizar existentes
- ❌ **No repitas código**: Extraer a utilidades/componentes
- ✅ **Todo componente debe ser reutilizable**: Genérico y configurable
- ✅ **Todo código debe documentarse**: JSDoc, comentarios explicativos
- ✅ **Todo debe tener tipado estricto**: `strict: true` en tsconfig
- ✅ **Todo debe seguir Clean Architecture**: Separación de capas
- ✅ **Todo debe seguir SOLID**: SRP, OCP, LSP, ISP, DIP
- ✅ **Todo debe tener manejo de errores**: Try-catch, validación
- ✅ **Todo debe ser responsive**: Mobile-first approach
- ✅ **Todo debe ser escalable**: Preparado para crecimiento

### Commits

Usar **Conventional Commits**:
```
feat: agregar funcionalidad
fix: corregir bug
docs: actualizar documentación
style: cambios de formato
refactor: refactorización de código
perf: mejoras de performance
test: agregar o actualizar tests
chore: cambios de configuración
```

### Control de Calidad

- ✅ ESLint debe pasar
- ✅ TypeScript sin errores
- ✅ Prettier aplicado
- ✅ Tests pasando (>80% coverage)
- ✅ Sin console.log en producción
- ✅ Sin any types (a menos que sea necesario)

---

## 📝 Convenciones de Código

### Naming

```typescript
// Constantes
const MAX_USERS = 100;
const API_BASE_URL = 'https://api.example.com';

// Variables y funciones
const userData = {};
function getUserById(id: string) {}

// Componentes React
function UserCard() {}

// Types e Interfaces
type User = { id: string; name: string };
interface IProperty { address: string; }

// Archivos
- Componentes: PascalCase.tsx
- Funciones: camelCase.ts
- Types: PascalCase.ts
- Constantes: UPPER_SNAKE_CASE.ts
```

### Estructura de Componentes React

```typescript
/**
 * Descripción del componente
 * @component
 * @example
 * return <UserCard user={user} onUpdate={handleUpdate} />
 */
interface UserCardProps {
  user: IUser;
  onUpdate?: (user: IUser) => void;
}

export const UserCard: React.FC<UserCardProps> = ({ user, onUpdate }) => {
  // Estado y efectos
  const [isLoading, setIsLoading] = useState(false);

  // Handlers
  const handleClick = () => {};

  // Render
  return <div>{user.name}</div>;
};
```

### Estructura de Funciones del Backend

```typescript
/**
 * Obtiene un usuario por ID
 * @param id - ID del usuario
 * @returns Promise<IUser>
 * @throws UserNotFoundError si no existe
 */
export async function getUserById(id: string): Promise<IUser> {
  try {
    const user = await userRepository.findById(id);
    if (!user) throw new UserNotFoundError(id);
    return user;
  } catch (error) {
    logger.error('Error getting user', { id, error });
    throw error;
  }
}
```

---

## 🗂️ Roadmap por Fases

### FASE 1: Arquitectura ✏️ **ACTUAL**
**Duración**: 1 semana  
**Dependencias**: Ninguna

#### Tareas:
- [x] Crear PROJECT_BLUEPRINT.md
- [ ] Setup monorepo (pnpm workspaces)
- [ ] Configurar Next.js 14
- [ ] Configurar Express backend
- [ ] Configurar TypeScript y ESLint
- [ ] Setup Docker
- [ ] Crear documentación inicial

**Criterios de Aceptación:**
- ✅ Repositorio con estructura definida
- ✅ Frontend y backend corren localmente
- ✅ Linter y formatter configurados
- ✅ Docker compose funcional
- ✅ README con instrucciones de setup

---

### FASE 2: Base de Datos
**Duración**: 2 semanas  
**Dependencias**: FASE 1

#### Tareas:
- [ ] Diseñar schema normalizado
- [ ] Crear tablas principales
- [ ] Configurar índices
- [ ] Implementar RLS (Row Level Security)
- [ ] Crear migraciones
- [ ] Seed datos de prueba
- [ ] Documentar modelo de datos

**Criterios de Aceptación:**
- ✅ Schema normalizado (3NF)
- ✅ Índices en columnas clave
- ✅ RLS configurada por roles
- ✅ Migraciones versionadas
- ✅ Documentación completa en DATABASE.md

---

### FASE 3: Autenticación
**Duración**: 2 semanas  
**Dependencias**: FASE 1, FASE 2

#### Tareas:
- [ ] Configurar NextAuth.js
- [ ] Implementar registro/login
- [ ] Crear roles (Admin, Agente, Cliente)
- [ ] Middleware de protección
- [ ] Dashboard base
- [ ] Tests de autenticación

**Criterios de Aceptación:**
- ✅ Login/registro funcional
- ✅ Roles con permisos
- ✅ Middleware protegiendo rutas
- ✅ Dashboard accesible solo a autenticados
- ✅ Tests pasando (>80% coverage)

---

### FASE 4: Landing Premium
**Duración**: 2 semanas  
**Dependencias**: FASE 3

#### Tareas:
- [ ] Hero section
- [ ] Buscador de propiedades
- [ ] Galería de propiedades
- [ ] Sección de servicios
- [ ] Testimonios
- [ ] Mapa interactivo
- [ ] Footer
- [ ] SEO y animaciones

**Criterios de Aceptación:**
- ✅ Responsive en mobile
- ✅ SEO tags completos
- ✅ Animaciones suaves
- ✅ Lighthouse >90
- ✅ Performance <3s LCP

---

### FASE 5: Gestión de Propiedades
**Duración**: 3 semanas  
**Dependencias**: FASE 3, FASE 4

#### Tareas:
- [ ] CRUD propiedades
- [ ] Filtros avanzados
- [ ] Sistema de favoritos
- [ ] Comparador de propiedades
- [ ] Mapa con listings
- [ ] Galería avanzada
- [ ] Tour virtual
- [ ] Videos y documentos

**Criterios de Aceptación:**
- ✅ Crear/editar/borrar propiedades
- ✅ Filtros funcionando (>5 criterios)
- ✅ Favoritos sincronizados
- ✅ Mapa interactivo
- ✅ Carga de multimedia optimizada

---

### FASE 6: CRM
**Duración**: 3 semanas  
**Dependencias**: FASE 3, FASE 5

#### Tareas:
- [ ] Gestión de clientes
- [ ] Gestión de leads
- [ ] Calendario/agenda
- [ ] Embudo de ventas
- [ ] Sistema de notas
- [ ] Seguimiento automático
- [ ] Integración de correos

**Criterios de Aceptación:**
- ✅ CRUD de clientes completo
- ✅ Embudo visual funcional
- ✅ Calendario integrado
- ✅ Historial de interacciones
- ✅ Notificaciones automáticas

---

### FASE 7: Panel Administrativo
**Duración**: 2 semanas  
**Dependencias**: FASE 6

#### Tareas:
- [ ] Dashboard con KPIs
- [ ] Gestión de usuarios
- [ ] Gestión de agentes
- [ ] Gestión de propiedades
- [ ] Módulo Blog
- [ ] SEO settings
- [ ] Reportes
- [ ] Configuración general

**Criterios de Aceptación:**
- ✅ Dashboard con 10+ métricas
- ✅ Gestión de usuarios completa
- ✅ Reportes exportables
- ✅ Configuración centralizada
- ✅ Auditoría de cambios

---

### FASE 8: CMS
**Duración**: 2 semanas  
**Dependencias**: FASE 7

#### Tareas:
- [ ] Editor de landing
- [ ] Editor de blog
- [ ] Gestor de servicios
- [ ] Gestor de testimonios
- [ ] Menús dinámicos
- [ ] SEO por página

**Criterios de Aceptación:**
- ✅ Editor WYSIWYG funcional
- ✅ Previsualización en tiempo real
- ✅ Versionado de cambios
- ✅ Publicación programada
- ✅ SEO completo por página

---

### FASE 9: Portal Cliente
**Duración**: 2 semanas  
**Dependencias**: FASE 8

#### Tareas:
- [ ] Favoritos del cliente
- [ ] Documentos
- [ ] Estado de compra
- [ ] Visitas programadas
- [ ] Mensajes con agente
- [ ] Notificaciones

**Criterios de Aceptación:**
- ✅ Acceso a favoritos
- ✅ Descarga de documentos
- ✅ Timeline de compra
- ✅ Chat con agente
- ✅ Notificaciones en tiempo real

---

### FASE 10: Portal Agente
**Duración**: 2 semanas  
**Dependencias**: FASE 9

#### Tareas:
- [ ] Gestión de clientes
- [ ] Agenda personalizada
- [ ] Cartera de propiedades
- [ ] Comisiones
- [ ] Reportes personales
- [ ] Herramientas de marketing

**Criterios de Aceptación:**
- ✅ Vista de clientes asignados
- ✅ Calendario sincronizado
- ✅ Cálculo automático de comisiones
- ✅ Reportes descargables
- ✅ Herramientas de seguimiento

---

### FASE 11: Sistema de IA
**Duración**: 3 semanas  
**Dependencias**: FASE 10

#### Tareas:
- [ ] Asistente IA
- [ ] Valuación automática
- [ ] Comparador inteligente
- [ ] Predicción de precios
- [ ] Recomendador de propiedades

**Criterios de Aceptación:**
- ✅ Asistente responde consultas
- ✅ Valuación con margen de error <10%
- ✅ Comparador optimizado
- ✅ Predicción entrenada
- ✅ Recomendaciones personalizadas

---

### FASE 12: Optimización Final
**Duración**: 2 semanas  
**Dependencias**: FASE 11

#### Tareas:
- [ ] SEO global
- [ ] Performance optimization
- [ ] Accesibilidad (WCAG)
- [ ] Testing exhaustivo
- [ ] Security audit
- [ ] Deploy en producción
- [ ] Monitoreo

**Criterios de Aceptación:**
- ✅ Lighthouse >95
- ✅ WCAG AA compliance
- ✅ Coverage >85%
- ✅ 0 vulnerabilidades críticas
- ✅ Deploy automatizado

---

## 🧩 Definición de Módulos

### Módulo: Usuarios y Autenticación
**Ubicación**: `apps/api/src/modules/auth`

**Responsabilidades**:
- Registro y login
- Generación de tokens JWT
- Refresh tokens
- Validación de credenciales

**Componentes**:
- `controllers/authController.ts`
- `services/authService.ts`
- `repositories/userRepository.ts`
- `validators/authValidator.ts`

---

### Módulo: Propiedades
**Ubicación**: `apps/api/src/modules/properties`

**Responsabilidades**:
- CRUD de propiedades
- Filtrado y búsqueda
- Gestión de multimedia
- Índices geoespaciales

**Componentes**:
- `controllers/propertyController.ts`
- `services/propertyService.ts`
- `repositories/propertyRepository.ts`
- `validators/propertyValidator.ts`

---

### Módulo: CRM
**Ubicación**: `apps/api/src/modules/crm`

**Responsabilidades**:
- Gestión de clientes
- Gestión de leads
- Embudo de ventas
- Calendario

**Componentes**:
- `controllers/crmController.ts`
- `services/leadService.ts`
- `repositories/clientRepository.ts`

---

### Módulo: IA
**Ubicación**: `apps/api/src/modules/ai`

**Responsabilidades**:
- Valuación automática
- Recomendaciones
- Predicción de precios

**Componentes**:
- `services/valuationService.ts`
- `services/recommendationService.ts`
- `utils/mlModels.ts`

---

## ✅ Criterios de Aceptación

### Antes de pasar a la siguiente fase, verificar:

#### Código
- [ ] Sin errores de TypeScript
- [ ] ESLint sin warnings
- [ ] Prettier aplicado
- [ ] Sin console.log excepto debug
- [ ] Sin `any` types (documentar excepciones)
- [ ] Código comentado y documentado

#### Testing
- [ ] Tests unitarios >80% coverage
- [ ] Tests de integración pasando
- [ ] Sin warnings en tests
- [ ] E2E tests para flujos críticos

#### Documentación
- [ ] README actualizado
- [ ] JSDoc en funciones públicas
- [ ] Ejemplos de uso
- [ ] Cambios en CHANGELOG.md

#### Performance
- [ ] Lighthouse >85
- [ ] Queries de BD optimizadas
- [ ] Imagen/videos comprimidos
- [ ] Caching implementado

#### Seguridad
- [ ] Validación de inputs
- [ ] Protección CSRF
- [ ] RLS en BD
- [ ] Secrets no committeados

#### Responsivo
- [ ] Mobile-first
- [ ] Breakpoints (sm, md, lg, xl)
- [ ] Touch-friendly
- [ ] Accesible (WCAG AA)

#### Escalabilidad
- [ ] Índices de BD
- [ ] Paginación implementada
- [ ] Caché estratégico
- [ ] Preparado para millones de registros

---

## 🚀 Próximos Pasos (FASE 1)

1. **Setup del Monorepo**
   ```bash
   pnpm init
   pnpm add -w -D turbo
   ```

2. **Crear workspaces**
   - `apps/web` (Next.js)
   - `apps/api` (Express)
   - `packages/types`
   - `packages/utils`
   - `packages/constants`

3. **Configurar TypeScript**
   - `tsconfig.base.json` en raíz
   - Path aliases

4. **Setup GitHub Actions**
   - Linting
   - Testing
   - Deploy preview

5. **Documentar decisiones arquitectónicas**
   - ADR (Architecture Decision Records)

---

## 📞 Contacto y Soporte

- **Repository**: github.com/mjaldunatepropiedades-source/Mjaldunate-propiedades-
- **Issues**: Para reportar bugs o solicitar features
- **Discussions**: Para preguntas y debates

---

**Última modificación**: 2026-06-26  
**Autorizado por**: Equipo de Desarrollo  
**Estado**: ✏️ En construcción - FASE 1
