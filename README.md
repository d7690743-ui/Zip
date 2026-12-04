# ZIP Splitter

Herramienta web local para dividir archivos grandes en partes numeradas, unirlas y verificar el manifiesto SHA-256.

## Uso

1. Abre `index.html` en un navegador moderno.
2. En **Dividir**, selecciona el archivo y el tamaño deseado por fragmento.
3. Descarga todos los fragmentos y el archivo `.manifest.json`.
4. Para reconstruirlo, entra en **Unir partes** y selecciona todas las partes y el manifiesto.
5. Pulsa **Unir y descargar**.

Los fragmentos se nombran `nombre.ext.001`, `nombre.ext.002`, etc. Deben conservarse todos. No son ZIP independientes.

## Privacidad y limitaciones

- Los archivos se procesan en el navegador; no se envían a un servidor.
- El código usa APIs nativas del navegador (HTML + JavaScript) para leer y descargar bytes. No usa PyScript: para esta operación binaria, las APIs del navegador evitan cargar un runtime Python adicional y facilitan el manejo de archivos.
- La comprobación SHA-256 del manifiesto usa Web Crypto y calcula el hash de cada fragmento.
- Archivos grandes pueden requerir memoria y espacio temporal. Si el navegador móvil se queda sin memoria, utiliza un navegador de escritorio.
- El navegador puede bloquear descargas múltiples; si ocurre, permite las descargas múltiples para este sitio y vuelve a intentarlo.

## Formato del manifiesto

Incluye el nombre original, tamaño total, tamaño de cada parte, cantidad de fragmentos y tamaño/hash SHA-256 esperado de cada fragmento.

## Seguridad

El proyecto no necesita permisos ni credenciales. Se recomienda usarlo desde una copia local de este repositorio si no se confía en el origen de la página.
