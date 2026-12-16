# QUALITY ICE - P2 - ENTREGA FINAL E3

Marca: Quality Ice - Joyeria urbana fina en Cumbaya, Quito. Plata .925 y moissanita.
Instagram: https://www.instagram.com/qualityice.925

## Abrir en VS Code
1. Descomprime quality-ice.zip en una ruta corta sin espacios ni tildes, fuera de OneDrive.
2. VS Code > File > Open Folder > quality-ice. Acepta Trust + extension recomendada (Astro).
3. Terminal > New Terminal:
   npm install
   npm run dev
4. Abre http://localhost:4321
5. Revisa a 360, 768 y 1280 px (DevTools > Toggle device toolbar).
6. Verificar: npm run verificar
7. Deten con Ctrl + C, cierra VS Code y sube el ZIP tal cual a Canvas.

## Desplegar en Cloudflare Pages

El repositorio ya esta publicado en GitHub: https://github.com/lopezr17000-wq/quality-ice

1. En Cloudflare, abre **Workers & Pages** y crea una aplicacion de **Pages** importando un repositorio Git.
2. Conecta GitHub y selecciona `lopezr17000-wq/quality-ice`.
3. Configura el proyecto con estos valores:
   - Nombre del proyecto: `quality-ice`
   - Rama de produccion: `main`
   - Comando de compilacion: `npm run build`
   - Directorio de salida: `dist`
   - Directorio raiz: `/` (raiz del repositorio)
4. Inicia el despliegue. Cloudflare construira el sitio y mostrara la direccion publica `https://quality-ice.pages.dev` cuando termine.

No hace falta agregar un adaptador de Cloudflare: este proyecto genera paginas estaticas con Astro y publica el contenido de `dist`.

## Que califica E3 y donde esta
- Todas las paginas completas: src/pages/index, catalogo, nosotros, cuidado, contacto
- Diseno fiel al plan: pack/plan.pdf + pack/brief.md
- Responsive: src/styles/global.css (media queries 768 / 769-1024 / 1280)
- Menu y pie en todas: src/layouts/Layout.astro
- Imagenes con alt: src/data/productos.json + cada <img> con alt
- Accesibilidad: skip link, foco visible, un h1 por pagina, aria-current, botones 44px
- Animacion segun brief: fade-up 0.6s + hover suave, con prefers-reduced-motion
- Codigo ordenado: un componente por archivo, sin duplicados, sin imports sin uso
- CAMBIOS.md completo, PRESENTACION.md con guion de 2 minutos

## Nota honesta sobre precios
Los precios NO estan publicados porque la marca vende por DM en Instagram. Cada pieza dice 'Consultar precio por Instagram' y enlaza a @qualityice.925. No se inventaron precios, telefono, correo, direccion exacta ni nombres de clientes.
