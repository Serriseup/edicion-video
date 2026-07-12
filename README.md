# Edición de vídeo con Remotion

<p align="center">
  <a href="https://github.com/remotion-dev/logo">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://github.com/remotion-dev/logo/raw/main/animated-logo-banner-dark.apng">
      <img alt="Animated Remotion Logo" src="https://github.com/remotion-dev/logo/raw/main/animated-logo-banner-light.gif">
    </picture>
  </a>
</p>

Proyecto de [Remotion](https://www.remotion.dev) para crear y renderizar vídeos con código (React + TypeScript).

## Requisitos

- Node.js 18 o superior
- npm

## Puesta en marcha en tu ordenador

```console
git clone <url-del-repo>
cd edicion-video
npm install
```

## Comandos

**Vista previa (editor interactivo en el navegador)**

```console
npm run dev
```

Abre el Remotion Studio, donde puedes ver la composición, ajustar props y previsualizar los cambios en tiempo real.

**Renderizar el vídeo**

```console
npx remotion render
```

Genera el archivo de vídeo final en `out/`. La primera vez descargará automáticamente una versión de Chrome Headless Shell necesaria para el renderizado.

**Comprobar tipos y estilo**

```console
npm run lint
```

**Actualizar Remotion**

```console
npx remotion upgrade
```

## Estructura del proyecto

- `src/index.ts` — punto de entrada, registra la raíz de composiciones.
- `src/Root.tsx` — declara las composiciones (duración, tamaño, fps).
- `src/Composition.tsx` — el vídeo de ejemplo, edítalo o duplícalo para crear los tuyos.
- `public/` — assets estáticos (imágenes, audio, etc.) accesibles desde las composiciones.
- `remotion.config.ts` — configuración del CLI (formato de imagen, Tailwind, etc.).

## Docs

- [Fundamentos de Remotion](https://www.remotion.dev/docs/the-fundamentals)
- [Servidor de Discord](https://discord.gg/6VzzNDwUwV)

## Licencia

Remotion es gratuito para equipos de hasta 3 personas. Para empresas más grandes puede requerirse una licencia: [condiciones aquí](https://github.com/remotion-dev/remotion/blob/main/LICENSE.md).
