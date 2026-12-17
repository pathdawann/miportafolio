# Portafolio de Patricia Mago

Portafolio personal de **Patricia Mago Gil**, desarrolladora frontend especializada en automatización de procesos y operaciones web, con formación en Comunicación Corporativa.

🔗 **Sitio en vivo:** https://patriciamago.vercel.app

## Qué contiene

- **Hero:** presentación y posicionamiento profesional.
- **Sobre mí:** perfil, enfoque de trabajo y stack tecnológico.
- **Casos de estudio:** plataformas y proyectos en producción explicados por problema, solución, rol y stack.
- **Trayectoria:** recorrido profesional.
- **Contacto:** vías directas de contacto y descarga del CV.

## Stack

- [Astro](https://astro.build) 6
- [Tailwind CSS](https://tailwindcss.com) 4 (vía `@tailwindcss/vite`)
- HTML, CSS, JavaScript y TypeScript

## Estructura

```text
/
├── public/            # CV, favicon e imágenes
├── src/
│   ├── components/    # Navbar, Hero, SobreMi, CasosEstudio, Trayectoria, Contacto
│   ├── pages/
│   │   └── index.astro
│   └── styles/
└── package.json
```

## Desarrollo local

Requiere Node.js 22.12 o superior.

```sh
npm install
npm run dev       # servidor de desarrollo en localhost:4321
npm run build     # genera el sitio en ./dist/
npm run preview   # previsualiza el build localmente
```
