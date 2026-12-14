# VisualBoost

> Sitio web de agencia de contenido visual estratégico para emprendedores y pymes.

## Descripción

Sitio web de **VisualBoost**, agencia especializada en contenido visual estratégico para ventas digitales de emprendedores y pymes. Construido con Astro para entregar HTML estático y cargar solo el JavaScript de los componentes que realmente lo necesitan.

Incluye formularios, FAQ, filtros de portafolio, meta tags y structured data para SEO, y una suite de pruebas end-to-end con Playwright.

## Stack

- Astro 4
- React 18 (islas interactivas)
- TypeScript
- Tailwind CSS 3.4
- Framer Motion
- Playwright (E2E)

## Requisitos

- Node.js 18 o superior
- npm

## Instalación y uso

```bash
npm install
npm run dev          # http://localhost:4321
npm run build        # salida estática en dist/
npm run preview

npx playwright test  # pruebas end-to-end
```

## Estructura del proyecto

```
"public/
    portfolio/
.github/
    agents/
    workflows/
e2e/
    example.spec.ts
public/
    portfolio/
    robots.txt
spec/
    site.spec.ts
src/
    components/
    data/
    layouts/
    pages/
    styles/
    env.d.ts
.env.example
.eslintrc.json
.gitignore
.prettierrc.json
astro.config.mjs
CLAUDE.md
DESPLIEGUE.md
package-lock.json
package.json
PERSONALIZACION.md
playwright.config.ts
postcss.config.js
QUICKSTART.md
README.md
REFERENCIA.md
setup.sh
SUMARIO.md
tailwind.config.js
tsconfig.json
```

## Notas

- La documentación extendida del proyecto está repartida en `QUICKSTART.md`, `PERSONALIZACION.md`, `DESPLIEGUE.md` y `REFERENCIA.md`.
- `node_modules/` está versionado en el repositorio; conviene eliminarlo del control de versiones y añadirlo a `.gitignore`.
