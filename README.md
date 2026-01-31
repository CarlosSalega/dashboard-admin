# Dashboard Admin

> Panel de administración moderno construido con Next.js, TailwindCSS y Radix UI.

## Descripción

Dashboard Admin es una aplicación web para la visualización y gestión de datos, con un diseño responsivo, sidebar interactivo, tablas dinámicas, gráficos y soporte de temas (claro/oscuro). Ideal como base para proyectos de administración, analítica o gestión documental.

## Características principales

- **Next.js 15** con App Router y SSR
- **TailwindCSS 4** para estilos rápidos y personalizables
- **Radix UI** y componentes personalizados accesibles
- Sidebar colapsable y navegación intuitiva
- Tabla de datos con drag & drop y paginación
- Gráficos interactivos con Recharts
- Soporte de temas (claro/oscuro, escalado)
- Arquitectura modular y escalable

## Instalación

1. Clona el repositorio:
    ```bash
    git clone git@github.com:CarlosSalega/dashboard-admin.git
    cd dashboard-admin
    ```
2. Instala dependencias:
    ```bash
    pnpm install
    # o npm install / yarn install
    ```
3. Inicia el servidor de desarrollo:
    ```bash
    pnpm dev
    # o npm run dev / yarn dev
    ```

Abre [http://localhost:3000](http://localhost:3000) para ver la app.

## Estructura del proyecto

- `src/app/` — Páginas y layout principal
- `src/components/` — Componentes reutilizables (sidebar, tablas, gráficos, etc.)
- `src/hooks/` — Custom hooks
- `src/lib/` — Utilidades
- `src/types/` — Tipos globales

## Tecnologías principales

- [Next.js](https://nextjs.org/)
- [React](https://react.dev/)
- [TailwindCSS](https://tailwindcss.com/)
- [Radix UI](https://www.radix-ui.com/)
- [Recharts](https://recharts.org/)

## Scripts útiles

- `pnpm dev` — Inicia el servidor de desarrollo
- `pnpm build` — Compila la app para producción
- `pnpm start` — Sirve la app compilada
- `pnpm lint` — Linting del código

## Licencia

MIT
