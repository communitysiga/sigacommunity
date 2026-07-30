# Sitio web de SiGa Community

Página única (one-page) de SiGa Community: estrategia y gestión de redes para
profesionales y marcas-persona.

**Hecha con HTML, CSS y JavaScript puros.** Sin frameworks, sin librerías, sin
paquetes de terceros y sin servidor. Son archivos estáticos: se abren en
cualquier navegador y se publican en cualquier hosting.

---

## Cómo verla en tu compu

Doble clic en `index.html`. Listo, no hace falta instalar nada.

Si querés verla como la va a ver Google (con las rutas reales), abrí la Terminal,
entrá a la carpeta y levantá un servidor local:

```bash
python3 -m http.server 8000
```

Después entrá a `http://localhost:8000` en el navegador.

---

## Qué hay en cada archivo

| Archivo | Qué es |
|---|---|
| `index.html` | Toda la página: los textos viven acá. |
| `assets/css/site.css` | Todos los estilos: colores, tipografías, medidas. |
| `assets/js/site.js` | El carrusel de clientes y el formulario. |
| `assets/fonts/` | Las tipografías de marca, guardadas en el propio sitio. |
| `assets/img/` | Logos, ícono, imagen para compartir en redes y **las fotos**. |
| `404.html` | La página que se ve si alguien entra a una dirección que no existe. |
| `_headers` | Configuración de seguridad para Netlify / Cloudflare Pages. |
| `robots.txt`, `sitemap.xml` | Para que Google indexe bien el sitio. |

---

## Cómo editar la página (sin saber programar)

### Cambiar un texto
Abrí `index.html` con cualquier editor de texto y buscá la frase que querés
cambiar. Cada sección arranca con un comentario grande que dice qué es
(`HERO`, `NOSOTROS`, `EQUIPO`, `SERVICIOS`, `CLIENTES`, `CONTACTO`, `FOOTER`).
Cambiás el texto entre las etiquetas y guardás. **No toques nada que esté entre
`<` y `>`.**

### Cambiar un color o una tipografía
Están todos juntos arriba de `assets/css/site.css`, en el bloque
`TOKENS DE MARCA`. Cambiás el valor una vez y se actualiza en toda la página.

```css
--bordo:       #501537;   /* bordó principal */
--bordo-claro: #7D3557;
--papel:       #F1E9DB;
--tinta:       #23181D;
--lima:        #E5FFAD;
```

### Poner las fotos del equipo
Guardá las dos fotos (blanco y negro, verticales, proporción 4:5) con estos
nombres exactos:

```
assets/img/equipo/simona.jpg
assets/img/equipo/gaston.jpg
```

Aparecen solas: no hay que tocar el código. Mientras no existan, se muestran las
iniciales sobre el fondo oscuro.

### Poner las fotos de perfil de los clientes
Mismo sistema. Guardá cada foto (cuadrada, mínimo 200×200) en
`assets/img/clientes/` con estos nombres:

```
mirai-contenidos.jpg          natalia-kusnir.jpg
mariaines-dermatologia.jpg    lacomidadedalia.jpg
dragabytorresderma.jpg        drcarreras-mastologia.jpg
dariojalfin.jpg               sebastianecu.jpg
```

### Cambiar un testimonio
En `index.html`, dentro de la sección `CLIENTES`, cada tarjeta tiene su párrafo
con clase `cliente__texto`. **Cuatro tarjetas todavía dicen "Espacio reservado
para el testimonio de esta cuenta": hay que reemplazarlas antes de publicar**
(mariaines.dermatologia, dragabytorresderma, dariojalfin y sebastianecu).

### Agregar o sacar un servicio
Copiá o borrá un bloque `<article class="servicio">…</article>` completo dentro
de la sección `SERVICIOS`. La grilla se reacomoda sola.

---

## El formulario de contacto

Hoy el formulario **no manda datos a ningún servidor**: valida lo que se escribe
y abre el programa de correo del visitante con el mensaje ya armado, dirigido a
`communitysiga@gmail.com`. Es la opción más segura posible, porque no hay ninguna
base de datos que se pueda filtrar ni hackear.

**Si preferís recibir los mensajes directo en tu casilla, sin que se abra el mail
del visitante:**

1. Creá una cuenta gratis en [Formspree](https://formspree.io) o
   [Web3Forms](https://web3forms.com) y copiá la URL que te dan.
2. Pegala en `assets/js/site.js`, en la línea `var FORM_ENDPOINT = '';`
3. En `index.html`, agregá ese dominio a `connect-src` dentro de la etiqueta
   `Content-Security-Policy` (si no, el navegador lo bloquea a propósito).

---

## Publicar el sitio

### Opción A — GitHub Pages (gratis, la más simple)
1. Subí el repositorio a GitHub (ver `SECURITY.md` para configurarlo bien).
2. En el repo: **Settings → Pages → Source: Deploy from a branch → main / (root)**.
3. En dos minutos queda publicado en `https://TUUSUARIO.github.io/NOMBRE-DEL-REPO/`.
4. Para usar `sigacommunity.com`: **Settings → Pages → Custom domain**, y en tu
   proveedor de dominio apuntá el DNS a GitHub. Dejá tildado **Enforce HTTPS**.

### Opción B — Netlify o Cloudflare Pages (recomendada por seguridad)
Conectás el repositorio y listo, sin comandos. La ventaja: estas plataformas sí
leen el archivo `_headers`, así que el sitio queda con **todas** las cabeceras de
seguridad activas (GitHub Pages no permite configurarlas).

> Si cambiás el dominio, acordate de actualizarlo en `index.html`
> (`canonical` y `og:url`), en `robots.txt` y en `sitemap.xml`.

---

## Seguridad

Ver [`SECURITY.md`](SECURITY.md) — qué protege al sitio y cómo blindar el
repositorio para que nadie de afuera pueda editarlo.

---

## Créditos

Diseño y contenido: SiGa Community (Simona Groisman y Gastón Barona).
Tipografías: Saira Extra Condensed, Instrument Serif y Hanken Grotesk
([SIL Open Font License](https://openfontlicense.org)).
Todo el contenido, los textos, los logos y las marcas son propiedad de
SiGa Community.
