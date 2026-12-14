# SAVIA como app instalable

Esta carpeta es una app web instalable (PWA). Funciona sin internet después de la primera carga.

## Cómo publicarla (gratis)
**Netlify Drop:** entra a app.netlify.com/drop y arrastra esta carpeta. Te da un enlace con https.
**GitHub Pages:** sube estos archivos a un repositorio, activa Pages en Settings y abre el enlace.
Debe abrirse con https para poder instalarse.

## Cómo instalarla en el celular
- **Android (Chrome):** menú de tres puntos, "Instalar app".
- **iPhone (Safari):** botón Compartir, "Agregar a pantalla de inicio".
- **Computadora (Chrome o Edge):** ícono de instalar en la barra de direcciones.

## Respaldo
En la pestaña Pacientes, "Exportar respaldo" descarga un archivo con todos tus pacientes y "Importar respaldo" los recupera o los pasa a otro dispositivo (une los planes por fecha sin borrar los que ya tengas).

## Importante
Los pacientes se guardan solo en el navegador de ese dispositivo. Si borras los datos del navegador, se pierden, y no se comparten entre celular y computadora.
Para actualizar la app, sube el nuevo index.html y cambia el número en `savia-v2` de sw.js.
