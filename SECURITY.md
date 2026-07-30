# Seguridad del sitio

Este documento explica **qué protege a la página** y **qué tenés que configurar
vos en GitHub** para que nadie de afuera pueda modificarla.

---

## 1. Por qué este sitio es muy difícil de atacar

La decisión de fondo: **no hay nada que hackear**. El sitio son archivos
estáticos. No tiene servidor propio, ni base de datos, ni panel de
administración, ni usuarios, ni contraseñas, ni WordPress, ni plugins.
La enorme mayoría de los sitios que se hackean caen por alguna de esas cosas.

| Riesgo típico | Por qué acá no aplica |
|---|---|
| Robo de contraseña del panel de administración | No hay panel ni login |
| Plugin/tema desactualizado con una falla conocida | No hay plugins ni dependencias |
| Inyección SQL / robo de la base de datos | No hay base de datos |
| Ataque a la cadena de suministro (una librería infectada) | Cero librerías de terceros |
| Robo de datos de los visitantes | No se guarda ni se envía ningún dato |
| Script externo comprometido (CDN, tipografías) | Todo está alojado en el propio sitio |

### Protecciones activas en el código

- **Content Security Policy (CSP) estricta.** En el `<head>` de `index.html`.
  Le dice al navegador: *cargá únicamente cosas de este mismo sitio.*
  Arranca en `default-src 'none'` (todo prohibido) y habilita sólo lo necesario.
  Si alguien lograra inyectar un script de otro dominio, el navegador lo bloquea.
- **Cero recursos externos.** Las tipografías están guardadas en
  `assets/fonts/`, no se piden a Google. Ningún tercero ve quién visita el sitio,
  y no hay proveedor externo que pueda caerse o ser comprometido.
- **Sin código en línea.** Nada de `<script>` ni `style=` sueltos en el HTML:
  todo vive en `site.css` y `site.js`. Eso permite mantener la CSP estricta.
- **Anti-clickjacking.** Si alguien intenta mostrar la página dentro de un
  `iframe` en otro sitio (para simular que es suyo o para engañar a la gente),
  el sitio lo detecta y se sale solo. En Netlify/Cloudflare se refuerza con las
  cabeceras `frame-ancestors` y `X-Frame-Options` del archivo `_headers`.
- **Enlaces externos protegidos.** Todos llevan `rel="noopener noreferrer"`:
  la página de destino no puede manipular la pestaña de origen.
- **El formulario no expone nada.** No viaja a ningún servidor. Los datos se
  limpian de caracteres de control (para que nadie inyecte cabeceras en el mail)
  y se limitan en largo. Tiene además una trampa anti-spam invisible.
- **Nunca se inserta HTML generado por el visitante.** El JavaScript usa
  `textContent`, nunca `innerHTML`, así que no hay forma de inyectar código
  (XSS). Tampoco hay `eval()` ni carga dinámica de scripts.
- **`_headers`** agrega, en Netlify o Cloudflare Pages: HSTS, `nosniff`,
  `Referrer-Policy`, `Permissions-Policy` (cámara, micrófono y ubicación
  bloqueados) y aislamiento de origen.

> **Nota sobre GitHub Pages:** no permite configurar cabeceras HTTP propias. La
> CSP viaja igual dentro del HTML y la protección contra `iframe` la resuelve el
> JavaScript. Si querés el nivel máximo de protección, publicá en **Cloudflare
> Pages** o **Netlify**, que sí leen `_headers`.

---

## 2. Que nadie de afuera pueda editar la página

Esta parte **no depende del código, depende de tu cuenta de GitHub**. Es acá
donde ocurren, en la práctica, casi todos los "hackeos" de sitios estáticos:
alguien entra a la cuenta, no al sitio.

### Obligatorio

1. **Verificación en dos pasos (2FA) en tu cuenta de GitHub.**
   `Settings → Password and authentication → Two-factor authentication`.
   Usá una app tipo Google Authenticator o 1Password, **no** SMS.
   Guardá los códigos de recuperación en un lugar seguro.
2. **Contraseña larga y única** para GitHub y para el mail asociado. Si te roban
   el mail, te pueden resetear GitHub: protegé los dos igual de bien.
3. **No agregues colaboradores** salvo que realmente los necesites. Cada persona
   con acceso de escritura puede modificar el sitio. Si sumás a alguien,
   dale el rol mínimo y sacalo cuando termine el trabajo.

### Muy recomendado

4. **Protegé la rama `main`.**
   `Settings → Rules → Rulesets → New branch ruleset` (o `Branches → Add rule`):
   - Target: `main`
   - ✅ Restrict deletions (que nadie pueda borrar la rama)
   - ✅ Block force pushes (que nadie pueda reescribir la historia)
   - ✅ Require a pull request before merging
   - ✅ Do not allow bypassing the above settings
5. **Activá la protección de secretos.**
   `Settings → Code security → Secret scanning` y **Push protection**: si alguna
   vez se te escapa una contraseña o una clave en un archivo, GitHub frena el
   envío.
6. **Revisá los accesos de aplicaciones cada tanto.**
   `Settings → Applications` y `Settings → Developer settings → Personal access
   tokens`. Sacá lo que no uses. Un token viejo con permisos amplios es una
   llave suelta.
7. **No habilites GitHub Actions si no las usás.**
   `Settings → Actions → General → Disable actions`. Menos superficie, menos
   riesgo.
8. **Si publicás con dominio propio, dejá tildado "Enforce HTTPS"** y activá el
   candado del dominio (*domain lock*) en tu proveedor de DNS. Robar el dominio
   es otra forma de "hackear" un sitio sin tocar el código.

### Qué NO subir nunca al repositorio

Ya está contemplado en `.gitignore`, pero por las dudas: contraseñas, claves de
API, tokens, PDFs internos, contratos, datos de clientes. Todo lo que subas a un
repositorio público es público **para siempre**, aunque después lo borres (queda
en el historial).

---

## 3. Reportar un problema

Si encontrás una vulnerabilidad, escribinos a **communitysiga@gmail.com**.
Por favor no la publiques hasta que la hayamos corregido.
