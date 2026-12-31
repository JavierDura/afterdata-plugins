# Patrones de Afterdata

Paquete de normas «afterdata». Cada sección `##` sustituye entera a la sección del mismo nombre de las normas básicas del ADK. Las secciones que no aparecen aquí siguen las normas básicas. Las normas de cada proyecto pueden sustituir a su vez cualquiera de estas secciones.

## Archivo nuevo

Todo archivo nuevo tiene, además de sus tablas de datos:

1. **La tabla `Global`**, con su ocurrencia principal `GLOBAL`, la clave `id` y los cuatro campos de control. Guarda los campos globales del archivo.
2. **La presentación `Inicio`**, sobre la ocurrencia `GLOBAL`. Es la primera que se abre con el archivo.
3. **La presentación `Vacia`**, sobre la ocurrencia `GLOBAL`, sin campos ni objetos. Es la última presentación que se abre antes de cerrar el archivo cuando se trabaja en local.

Si un archivo existente no tiene alguno de estos elementos, no se crean sin pedirlo.

## Tema

Las presentaciones nuevas usan el tema `UI Kit` si el archivo lo tiene. Si no lo tiene, usan el tema de la presentación `Inicio` y el agente avisa de que falta `UI Kit`.

## Creating a table

Una tabla nueva no está terminada hasta que tiene todo esto, en este orden, aunque la petición no lo mencione:

1. **La tabla**, en singular. Ver «Tables» en `naming.md`.
2. **Su ocurrencia principal**, con el nombre de la tabla en mayúsculas y un color propio que no use ninguna otra tabla.
3. **La clave primaria `id`**: texto, autointroducida con `Get ( UUID )`, prohibida su modificación, valor único y no vacío, indexación completa y comentario «Llave primaria».
4. **Los cuatro campos de control `z_`**, al final de la lista de campos. Ver «Fields» en `naming.md`.
5. **Su ocurrencia de desarrollador `@Tabla`**, del mismo color, contraída en el gráfico y sin relaciones.
6. **Su presentación de desarrollador `@Tabla`.** Ver «Presentación de desarrollador».
7. **Su presentación de usuario**, en plural, sobre la ocurrencia principal, solo si la petición la pide.
8. **Una frase al usuario** con lo creado y cada decisión tomada.

Las claves externas `id_Tabla` son de texto, con indexación.

## Blank layout

No se crean presentaciones vacías por tabla. Los guiones que necesitan el contexto de una tabla usan su presentación de desarrollador `@Tabla`.

## Presentación de desarrollador

Cada tabla tiene una presentación de desarrollador:

- Se llama `@` seguido del nombre de la tabla en singular, y usa la ocurrencia `@Tabla`.
- Va en la carpeta de presentaciones `Developer`.
- Solo admite la vista de tabla, que es también su vista por defecto.
- Contiene todos los campos de la tabla en el orden de la lista de campos, incluidos los campos de control.
- En la cabecera lleva una etiqueta con estilo `Cabecera Developer` que muestra el número de registro, el total, la cuenta y la tabla, con este texto:
  `{{1010}} : Registro  {{1020}} de {{1007}}  –  Login = {{1032}} : {{1094}}{{1040}} | TABLA = {{1061}}`

## Botones

Todo botón tiene activada la opción «Activar cursor de mano sobre el botón». Vale también para los botones de ventana emergente y para cada segmento de una barra de botones. Al comprobar una presentación, el agente revisa que ningún botón la tenga desactivada.

## Script commenting headers

Todo guión empieza con esta cabecera de comentarios, con estas líneas exactas y en este orden. Los títulos van alineados como se muestra:

| Línea | Comentario |
|---|---|
| 1 | *(vacío)* |
| 2 | `=================================================` |
| 3 | `   Propósito:            ` qué hace el guión, en una frase |
| 4 | `   Parametros:           ` los parámetros y si son requeridos u opcionales; «ninguno» si no tiene |
| 5 | `   Llamado desde:        ` desde dónde se llama, como `(botón) @ Nombre de la presentación` o `(disparador) @ Nombre del disparador` |
| 6 | `   Devuelve:             ` lo que devuelve con Salir del guión; «nada» si no devuelve nada |
| 7 | `   Autor:                ` el nombre de quien crea el guión |
| 8 | `   Dependencias:         ` funciones personalizadas o plugins que necesita; «ninguna» si no hay |
| 9 | `   Notas:                ` comentarios varios; vacío si no hay |
| 10 | `=================================================` |
| 11 | *(vacío)* |
| 12 | *(vacío)* |
| 13 | *(vacío)* |

Después de la cabecera empieza el cuerpo del guión.
