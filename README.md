# Portfolio Tech — Daniel Aparisi

Portfolio personal de desarrollo web con estética de terminal, bilingüe (español / inglés) y diseño responsivo.

## Stack tecnológico

- **Astro 7** + **TypeScript**
- **Tailwind CSS v4** (`@tailwindcss/vite`)
- **JetBrains Mono** (`@fontsource-variable/jetbrains-mono`)
- **@astrojs/sitemap** y **Prettier** (`prettier-plugin-astro`)
- Despliegue configurado para **Netlify** (`netlify.toml`)

## Características

- Secciones principales: Hero (`whoami`), Sobre mí, Stack técnico, Proyectos, Trayectoria y Contacto.
- Soporte multiidioma (`es` / `en`) centralizado en `src/data/site.ts`.
- Interfaz inspirada en terminal (`TerminalChrome`, `CommandLabel`, `GridBackground`).

## Puesta en marcha

```bash
npm install
npm run dev
```

### Scripts disponibles

| Comando | Descripción |
| --- | --- |
| `npm run dev` | Servidor de desarrollo local |
| `npm run check` | Verificación de tipos y plantillas con `astro check` |
| `npm run build` | Verificación (`astro check`) y build de producción |
| `npm run preview` | Vista previa del build generado |
| `npm run format` | Formateo de código con Prettier |
