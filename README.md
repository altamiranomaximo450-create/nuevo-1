# Tu web — Silleteros Profesionales

Guía simple para ver tu web, subirla a internet y editar los datos vos mismo, sin saber programar.

---

## ⚠️ Antes de publicarla: cargá el teléfono real

El teléfono y el WhatsApp vienen a propósito con un número de relleno (`011 0000-0000`) que **no funciona**. Antes de que la web sea pública, entrá a `lib/manifest.js` y cambiá estos tres campos por los reales (ver sección 3 más abajo):

- `telefono`
- `whatsappNumero`
- `whatsappDisplay`

---

## 1. Ver la web en tu computadora

Hacé doble clic en el archivo `index.html`. Se abre en tu navegador (Chrome, Edge, etc.) y ya podés verla y probarla, incluso sin internet.

---

## 2. Subir la web a Hostinger

1. Entrá a tu **hPanel de Hostinger** → **Administrador de archivos** (File Manager).
2. Abrí la carpeta `public_html` de tu dominio.
3. Si hay archivos viejos ahí (por ejemplo un `index.html` de prueba), podés borrarlos o hacer una copia de respaldo primero.
4. Arrastrá **todos los archivos y carpetas** de esta carpeta (incluido el archivo `.htaccess`, que puede estar oculto) dentro de `public_html`.
5. Esperá unos segundos y entrá a tu dominio desde el navegador. Ya está online.

**Importante:** el archivo `.htaccess` empieza con un punto y algunos programas no lo muestran. En el Administrador de archivos de Hostinger, activá "Mostrar archivos ocultos" para verificar que se subió.

---

## 3. Qué podés editar vos mismo (con el Bloc de notas)

Todo lo que cambia seguido está en un solo archivo: **`lib/manifest.js`**

Hacé clic derecho sobre ese archivo → **Abrir con** → **Bloc de notas**. Ahí vas a encontrar, bien separado y comentado:

- **Teléfono y WhatsApp** — cambiá el número en `telefono`, `whatsappNumero` y `whatsappDisplay`. El de `whatsappNumero` va sin espacios ni el signo +, empezando con 54 9 y el código de área (ejemplo: `5491121579180`). Los otros dos son solo para mostrar como texto, en formato normal (ejemplo: `011 2157-9180` y `11 2157-9180`).
- **Dirección, horarios y zona de trabajo**
- **Servicios** — agregá, borrá o cambiá el texto de cada servicio. Cada uno es una línea que empieza con `{ categoria: ...`
- **A quién servimos** (consorcios, empresas, etc.)
- **Preguntas frecuentes del chatbot** — el texto de la pregunta y de la respuesta
- **Galería de fotos** — qué archivo de foto se muestra y su texto

Después de editar:
1. Guardá el archivo (Ctrl + S). El Bloc de notas puede preguntar el formato — dejalo como está.
2. Si estás mirando la web en la computadora, apretá F5 para ver los cambios.
3. Si ya está subida a Hostinger, volvé a subir el archivo `lib/manifest.js` reemplazando el anterior.

**No hace falta tocar ningún otro archivo** para estos cambios.

---

## 4. Cómo cambiar las fotos

1. Las fotos están en la carpeta `assets/img/`.
2. Para reemplazar una foto: borrá la que no querés y subí la nueva **con el mismo nombre exacto** (por ejemplo `trabajo-fachada-pintura.jpg`).
3. Si querés agregar una foto nueva a la galería: subila a `assets/img/` y agregá una línea en la sección `galeria` de `lib/manifest.js` con el nombre del archivo y un texto corto.

Las fotos que ya están cargadas son reales, sacadas del Instagram **@silleterodamy**. Si subís fotos nuevas, que sean fotos reales de trabajos — no uses fotos bajadas de internet.

---

## 5. El botón de WhatsApp y el botón de chat

El botón de WhatsApp (verde) aparece en el menú de arriba, en la portada, flotando abajo a la derecha en todo momento, y en la sección de presupuesto. Todos usan el mismo número, que se edita en un solo lugar: `whatsappNumero` dentro de `lib/manifest.js`. Cambiás ahí una vez y se actualiza en todos los botones.

Arriba del botón de WhatsApp hay un segundo botón flotante (oscuro, con un ícono de mensaje) que abre el **chatbot de preguntas frecuentes** desde cualquier parte de la página, sin tener que scrollear hasta la sección de preguntas. Es el mismo chatbot, solo que accesible en todo momento. Las preguntas y respuestas que muestra salen de la sección `faqs` de `lib/manifest.js`.

---

## 6. Si algo no se actualiza

- Si cambiaste `lib/manifest.js` y no ves el cambio: apretá **Ctrl + Shift + R** en el navegador (recarga forzada, borra la caché).
- Si subiste una foto nueva y no aparece: revisá que el nombre del archivo en `manifest.js` sea **exactamente igual** al nombre del archivo subido (mayúsculas, minúsculas y guiones incluidos).
- Si el mapa del footer no carga: revisá que la dirección esté bien escrita en `manifest.js`, en el campo `mapaEmbedSrc`.
- Si necesitás ayuda con algo más técnico, guardá una copia de esta carpeta antes de tocar nada y consultá con quien te hizo la web.

---

## 7. Qué no conviene tocar

Los archivos `css/style.css` y `js/main.js` controlan el diseño y el funcionamiento del sitio (colores, animaciones, chatbot, formulario). No hace falta editarlos nunca para uso normal — todo lo editable está en `lib/manifest.js`. Si los tocás sin saber programar, podés romper el diseño de la web.
