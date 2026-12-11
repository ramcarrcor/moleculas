# Moléculas en realidad aumentada

Página que muestra en realidad aumentada (RA) las moléculas de la app **Moléculas TRPECV e IR**: geometría según la TRPECV, longitudes de enlace, enlaces dobles y triples, y pares libres. Funciona en el navegador del celular, sin instalar ninguna app.

- **Android:** Chrome + «Servicios de Google Play para RA».
- **iPhone:** Safari (AR Quick Look).
- **Escala:** 1 Å del modelo = 5 cm (se puede pellizcar para cambiar el tamaño).

---

## 1. Usar la app de moléculas (en la computadora)

### Pestaña «Ejemplos TRPECV»
1. Toca una fórmula (por ejemplo H₂O o SF₄).
2. Gira la molécula arrastrando y acércala con la rueda del ratón.
3. En el panel derecho toca una fila de **Ángulos**: el ángulo se marca en verde sobre el modelo.
4. Abajo verás el **espectro IR** y la tabla de **modos normales**. Toca un modo para resaltarlo en el espectro.

### Pestaña «Modo libre»
| Acción | Cómo |
|---|---|
| Poner un átomo | Elige el elemento (C, O, N…) y toca el lienzo vacío. |
| Alargar la cadena | Toca un átomo del **mismo** elemento que tienes seleccionado. |
| Cambiar un átomo | Toca un átomo de **otro** elemento con el elemento nuevo seleccionado. |
| Enlazar | Arrastra desde un átomo; suelta en vacío (átomo nuevo) o sobre otro átomo (los une). |
| Enlace doble o triple | Elige `=` o `≡` antes de enlazar, o toca un enlace para ir de simple a doble y luego a triple. |
| Corregir | **Mover**, **Borrar**, **Deshacer**, **Limpiar**. |

- Los H se completan solos según la valencia.
- Un átomo en **rojo** tiene más enlaces de los que permite su valencia.
- **Comparar isómeros:** pulsa «Guardar esta molécula», arma o carga otra, y la tabla te dice si son isómeros de función o de cadena/posición.

---

## 2. Publicar la página de RA (una sola vez)

1. **Prepara el archivo.** Descarga `ra.html` y cámbiale el nombre a `index.html` (en minúsculas).
2. **Crea tu cuenta** en [github.com](https://github.com) (Sign up) y confirma tu correo. Tu nombre de usuario formará parte de la dirección de la página.
3. **Crea el repositorio.** Botón verde **New** → *Repository name:* `moleculas-ra` → deja **Public** → **Create repository**.
4. **Sube `index.html`.** Pulsa «uploading an existing file», arrastra el archivo y pulsa **Commit changes**.
5. **Activa GitHub Pages.** **Settings** → **Pages** → *Source:* **Deploy from a branch** → *Branch:* **main**, carpeta **/ (root)** → **Save**.
6. Espera 1–2 minutos y recarga. Arriba aparecerá:
   `Your site is live at https://TU-USUARIO.github.io/moleculas-ra/`

---

## 3. Ver una molécula en RA

1. En la app, debajo del modelo 3D, pulsa **«Ver en RA (celular)»**.
2. Pega tu dirección `https://TU-USUARIO.github.io/moleculas-ra/` en el campo **«Dirección https de su página RA»** y pulsa fuera del campo. (Se guarda en ese navegador.)
3. Elige la molécula (ejemplo o una tuya del Modo libre). Aparece un **código QR**.
4. Escanéalo con la cámara del celular y abre el enlace: **Chrome** en Android, **Safari** en iPhone.
   - Si no aparece el QR, pulsa **«Copiar enlace»** y mándatelo al celular (WhatsApp, correo).
5. En el celular pulsa **«Ver en mi mesa»**, apunta a una superficie plana con buena luz y mueve el teléfono despacio hasta que la molécula se asiente.
6. Camina alrededor, pellizca para agrandarla o arrástrala para moverla.

> Cada molécula tiene su propio QR: si cambias de molécula en la app, vuelve a escanear.

---

## 4. Problemas comunes

| Problema | Solución |
|---|---|
| No aparece «Ver en mi mesa» | Android: instala o actualiza «Servicios de Google Play para RA» y usa Chrome. iPhone: abre el enlace en Safari, no dentro de WhatsApp. |
| GitHub muestra **404** | Revisa que el archivo se llame exactamente `index.html` y espera unos minutos. |
| La página dice que no llegó ninguna molécula | Abre el enlace completo del QR, o pega el enlace en el cuadro de la página y pulsa «Cargar molécula». |
| La molécula no se asienta | Más luz, una superficie con textura (no un vidrio liso) y movimiento lento. |

**Prueba recomendada:** empieza con H₂O. Si el agua aparece sobre tu mesa, todo quedó bien configurado.
