# Gokinjo Boukentai · Traducción al castellano

[![Invítame a un café en Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/johanderohan)

Ficha del proyecto, capturas y más traducciones al castellano en **[Parches en Castellano](https://parchesencastellano.com/traducciones/super-nintendo/gokinjo-boukentai)**.

Mana empieza su último curso de infantil. Antes de ir al cole hay que saludar a toda la familia, incluso al pez. Y el domingo le espera una misión en la Cueva del Tiempo.

[Descargar la versión 1.0](../../releases/tag/v1.0) · Super Nintendo / Super Famicom · En revisión

## Qué incluye

Traducción a partir de la edición japonesa de Pioneer LDC. Incluye la historia, las conversaciones del barrio, las clases, los combates, las fichas de objetos, los menús, los desenlaces y los créditos. Se conserva el logotipo japonés.

El teclado permite cuatro caracteres. Con START aceptas el nombre, con A escribes y con B borras. Usa Pág. para acceder a las vocales acentuadas y la ñ. En las ranuras de guardado, «m.» indica el mes y «d.» el día.

## Cómo aplicar el parche

1. Extrae de tu propia copia japonesa el archivo `Gokinjo Boukentai (Japan).sfc`, sin cabecera de copiador ni otros parches. Debe ocupar 2.621.440 bytes y tener MD5 `c29077648552ce87a60726d9dba27b55`.
2. En Delta Patcher, selecciona el original y `Gokinjo.Boukentai.ES.v1.0.xdelta`. Guarda el resultado en otro archivo.
3. Comprueba que la ROM traducida ocupa 4.194.304 bytes y tiene MD5 `ab07ff62f98242b09385efb3166dbcc8`.
4. Abre la ROM en Snes9x. Conserva una copia de seguridad de las partidas y evita cargar estados rápidos de otras versiones.

También puedes usar xdelta3 desde una terminal.

```sh
xdelta3 -d -s "Gokinjo Boukentai (Japan).sfc" Gokinjo.Boukentai.ES.v1.0.xdelta "Gokinjo Boukentai ES.sfc"
```

SHA-256 del parche — `68df5a56785c7c96a93564c57acc6a958d4ecb78428b45477b590ccb60ceedd0`

## Cambios y pruebas

### 1.0 · 28 de diciembre de 2026

Primera versión pública. Se han releído en la ROM 7.142 registros de diálogo y exploración, incluidos los repetidos. También se han comprobado 1.867 posiciones de menús, objetos, clases y combate. Se ha adaptado la selección de retratos para que funcione con los nombres en castellano.

En Snes9x se ha jugado desde el comienzo hasta superar la primera mazmorra. Se han comprobado el colegio, el primer domingo, el combate, la persuasión, el guardado y la carga tras cerrar el emulador. La selección de clases se ha probado al volver el lunes. Para revisar los menús de copia, borrado y V-MAX se prepararon pruebas con indicadores de memoria. No se ha completado el juego ni se han comprobado todas las rutas o finales en su contexto. Falta la prueba en consola física.

Algunos nombres y comandos están abreviados. Pueden quedar errores de contexto, espaciado, nombres propios y pequeños rótulos decorativos en japonés. Los registros dañados o ambiguos del original se han interpretado con ayuda de las escenas cercanas. Traducción y revisión asistidas por IA, sin revisión humana independiente.

Si encuentras un error, indica la versión, el lugar y cómo reproducirlo en [Incidencias](../../issues). Una captura y una partida anterior al problema ayudan a comprobarlo.

## Aviso legal

Proyecto de aficionados sin relación oficial con los titulares del juego. Todos los derechos pertenecen a sus respectivos propietarios. Solo se distribuye el parche. Necesitas tu propia copia del original.
