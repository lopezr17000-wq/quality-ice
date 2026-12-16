# CAMBIOS - QUALITY ICE - ENTREGA FINAL E3
Autor: Joaquin Lopez - UIDE - Introduccion a la Cultura Digital - Parcial 2
Fecha final: 16 de noviembre de 2026

## Que es este proyecto
Sitio web de la marca real Quality Ice (@qualityice.925), joyeria urbana fina en Cumbaya, Quito. Plata .925 y moissanita, con certificado GRA. Pedidos por DM en Instagram.

## E3 - Entrega final - Que se dejo listo para la nota completa
1. Todas las paginas completas segun el brief (0.75)
   - Inicio (/): Hero, Coleccion destacada (3), Por que (3), Como comprar (3 pasos), Testimonios (3), CTA. Un h1: "Brilla sin pedir permiso."
   - Catalogo (/catalogo): las 6 piezas reales con categoria, descripcion y "Consultar precio por Instagram". Un h1.
   - Nosotros (/nosotros): historia, valores (autenticidad, calidad, cercania) y foto Cruz baguette. Un h1.
   - Cuidado (/cuidado): si/no de cuidado + 4 preguntas frecuentes con <details>. Un h1.
   - Contacto (/contacto): Instagram + mensaje listo para copiar + formulario que prepara el mensaje (no envia nada solo). Un h1.
2. Diseno fiel al plan (0.50)
   - Se siguio pack/plan.pdf y pack/brief.md: negro #0A0A0A, crema #F5EFE3, dorado #C9A86A, Titular + Texto locales, botones pildora dorados.
3. Responsive 360 / 768 / 1280 (0.50)
   - A 360: menu apilado, boton a ancho completo, titulos mas chicos.
   - A 768-1024: grilla de 3 pasa a 2 columnas.
   - A 1280: ancho maximo 1160 px. Reglas en src/styles/global.css.
4. Menu y pie en todas las paginas (0.25)
   - src/layouts/Layout.astro pone el mismo Header (logo, nav, boton Instagram) y Footer (marca, Instagram, ubicacion) en las 5 paginas. Nav con aria-label y pagina activa con aria-current.
5. Imagenes con alt y textos (0.25)
   - 6 fotos en pack/imagenes y public/imagenes. Cada <img> tiene alt descriptivo desde src/data/productos.json. Textos reales del Instagram de la marca, sin Lorem.
6. Accesibilidad (0.25)
   - Un h1 por pagina, enlace "Saltar al contenido", foco visible dorado de 3px en enlaces/botones/campos, botones minimo 44px, contraste crema sobre negro y negro sobre dorado, labels en todos los campos, lang="es".
7. Animacion segun el brief (0.25)
   - Solo fade-up sutil de 0.6s al cargar el Hero + hover suave en tarjetas (sube 3px) y botones. Nada que parpadee ni se mueva solo. Con prefers-reduced-motion:reduce se apaga toda animacion.
8. Codigo ordenado y sin errores (0.25)
   - Un componente por archivo en src/components, un layout, datos en src/data/productos.json, estilos en un solo global.css. Sin archivos duplicados, sin imports sin uso, sin Lorem. Comando de verificacion: npm run verificar (astro build).
9. CAMBIOS.md completo (0.25)
   - Este archivo, actualizado en E3, con lo que se hizo en avance y en final.
10. Presentacion del sitio (0.50)
    - PRESENTACION.md con guion de 2 minutos, orden de pantallas y respuestas a preguntas frecuentes.
11. ZIP con todo (0.25)
    - Carpeta quality-ice/ con pack/, src/, public/, README, CAMBIOS, PRESENTACION, package.json, astro.config.mjs. Sin node_modules ni dist.

## Avance (P2) - Lo que ya estaba
- Pack integrado, identidad aplicada, marco y paginas, Inicio completo, contenido real, CAMBIOS al dia.

## Lo que NO se invento (importante para no perder puntos)
- Precios: la marca vende por DM. En todo el sitio dice "Consultar precio por Instagram".
- Telefono, correo, direccion exacta y nombres de clientes: no se inventaron. El formulario de contacto no envia nada solo, solo prepara el mensaje para el DM.
- Testimonios: resumidos del tono de los comentarios de la marca, sin inventar nombres ni capturas.

## Como verificar antes de subir (checklist del estudiante)
- [ ] npm install
- [ ] npm run dev -> http://localhost:4321
- [ ] Revisar 360, 768 y 1280 px
- [ ] Presionar Tab y ver el foco dorado + el enlace "Saltar al contenido"
- [ ] npm run verificar (debe compilar sin errores)
- [ ] Ctrl + C, cerrar VS Code, subir el ZIP tal cual a Canvas
