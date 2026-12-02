# Farmacia Andes — Catálogo Digital y Vademécum

![Next.js](https://img.shields.io/badge/Next.js-15-black?logo=next.js)
![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?logo=tailwindcss&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgres_Fallback-3ECF8E?logo=supabase&logoColor=white)
[![Next.js CI](https://github.com/Jorcsstro/farma_andes/actions/workflows/ci.yml/badge.svg)](https://github.com/Jorcsstro/farma_andes/actions/workflows/ci.yml)

Plataforma web para **Farmacia Andes** construida con **Next.js 15 (App Router)**, **React 19** y **TypeScript**, orientada a la exploración de catálogo farmacéutico, consulta de vademécum técnico y orientación sobre uso racional de medicamentos.

---

## Rutas Activas

| Ruta | Descripción |
| :--- | :--- |
| `/` | Portada principal (`AndesHome`) con buscador y productos destacados |
| `/productos` | Catálogo filtrable y paginado (`AndesCatalog`) |
| `/productos/[slug]` | Ficha de detalle de producto generada estáticamente (`generateStaticParams`) |
| `/vademecum` | Listado de principios activos y fichas farmacológicas |
| `/vademecum/[slug]` | Ficha técnica de vademécum combinando fichas editoriales y catálogo |
| `/uso-racional-de-medicamentos` | Sección informativa y orientación al paciente (referencia MINSAL) |

---

## Arquitectura y Aspectos Técnicos

* **Fuente de datos resiliente (`lib/products.ts`):** consulta catálogo desde **Supabase** cuando están configuradas las variables de entorno (`NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`) con revalidación cacheada (`unstable_cache`), y aplica **fallback local automático** (`data/products.ts`) para garantizar compilación y operación continua sin dependencias externas.
* **Vademécum unificado (`lib/vademecum.ts`):** combina fichas editoriales curadas (`data/vademecum.ts`) con fichas derivadas automáticamente de productos de categoría Medicamentos.
* **Seguridad HTTP (`next.config.ts`):** cabeceras configuradas para todas las rutas (`X-Content-Type-Options: nosniff`, `X-Frame-Options: SAMEORIGIN`, `Referrer-Policy`, `Permissions-Policy`) y `remotePatterns` explícitos para imágenes.
* **Auditoría técnica:** detalle de arquitectura, rutas y limpieza de código en [`docs/project-audit.md`](docs/project-audit.md).

---

## Ejecución Local

### 1. Instalar dependencias

```bash
npm install
```

### 2. Configurar variables de entorno (opcional)

Si deseas conectar una instancia de Supabase, copia `.env.example` a `.env.local` y completa tus credenciales:

```bash
cp .env.example .env.local
```

> Sin `.env.local`, el proyecto funciona con el catálogo fallback local.

### 3. Comandos disponibles

```bash
npm run dev     # Servidor de desarrollo
npm run lint    # Verificación ESLint
npm run build   # Build de producción
npm run start   # Servidor en modo producción
```
