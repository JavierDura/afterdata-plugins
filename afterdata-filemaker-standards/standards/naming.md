# Convenciones de nomenclatura de Afterdata

Paquete de normas «afterdata». Se aplica regla a regla después de las normas básicas del ADK: donde habla del mismo tipo de elemento, la sustituye; lo que no trata sigue las normas básicas. Las normas de cada proyecto (`.adk/standards/`) pueden cambiar a su vez estas reglas.

En todos los nombres: sin acentos, sin eñes y sin espacios, salvo donde una regla diga otra cosa (presentaciones de usuario y guiones).

## Tables

- El nombre de la tabla va en singular y empieza por mayúscula: `Persona`, `Empresa`, `Producto`.
- Si tiene varias palabras, van juntas y cada una empieza por mayúscula: `LineaPedido`.
- Todo archivo tiene una tabla llamada `Global`. Ver «Archivo nuevo» en `patterns.md`.

## Fields

- **Clave primaria:** se llama `id`, en minúsculas. Es de texto y su valor se autointroduce con `Get ( UUID )`.
- **Clave externa:** `id_` seguido del nombre de la tabla a la que apunta, tal como se escribe la tabla: `id_Empresa`, `id_Direccion`. Es de texto.
- **Resto de campos:** en minúsculas. Si el nombre tiene varias palabras, van juntas y la segunda y siguientes empiezan por mayúscula: `nombre`, `fechaCreacion`, `importeTotal`.
- **Campos booleanos:** `is` seguido del nombre, con la primera letra en mayúscula: `isActivo`, `isPagado`.
  - Es numérico y solo admite `1` o `0`: `1` cuando se cumple lo que dice el nombre (está activo, está pagado) y `0` cuando no se cumple.
  - Nunca está vacío. La validación se hace siempre y exige un valor no vacío, entre 0 y 1 y entero.
  - Siempre tiene un valor autointroducido, que es el estado normal del registro al crearlo. Un cliente nuevo está activo, así que `isActivo` empieza en `1`. Un pedido nuevo no está pagado, así que `isPagado` empieza en `0`. Al terminar, el agente dice qué valor inicial ha puesto y por qué.
  - Si se muestra como casilla, usa una lista de valores con `1` y `0`, en ese orden, y la opción de mostrar una sola casilla. Así, al desmarcarla guarda `0` y no deja el campo vacío.
- **Campos globales** (con almacenamiento global): todo en mayúsculas y sin separación entre palabras: `FILTROFECHA`, `USUARIOACTUAL`. No llevan sufijo.
- **Campos de sumario:** empiezan por `sumario` seguido de lo que suman, con la primera letra de cada palabra en mayúscula: `sumarioImporte`, `sumarioUnidades`. No llevan sufijo.
- **Campos de control:** son cuatro en cada tabla, con estos nombres exactos y en este orden:
  - `z_RecordCreationAccount`: texto. Autointroduce la cuenta que crea el registro.
  - `z_RecordCreationTimestamp`: fecha y hora. Autointroduce la fecha y hora de creación.
  - `z_RecordModificationAccount`: texto. Autointroduce la cuenta que modifica el registro.
  - `z_RecordModificationTimestamp`: fecha y hora. Autointroduce la fecha y hora de modificación.

  Los cuatro prohíben la modificación del valor durante la introducción de datos. El prefijo `z_` hace que aparezcan al final de la lista de campos.

## Table occurrences

- **Ocurrencia principal:** cada tabla tiene una ocurrencia con su nombre entero en mayúsculas: `EMPRESA`, `TRABAJADOR`, `LINEAPEDIDO`. Es la que usa la presentación de usuario principal de esa tabla.
- **Ocurrencias relacionadas:** el nombre de la ocurrencia de origen en minúsculas, un guion bajo y el nombre de la tabla de destino en mayúsculas: `empresa_TRABAJADOR` (trabajadores de una empresa), `trabajador_EMPRESA` (empresa de un trabajador).
- **Descripción auxiliar:** cuando hacen falta dos ocurrencias con el mismo origen y destino, se añade al final una descripción en minúsculas separada por dos guiones bajos: `empresa_PERSONA__listado`.
- **Ocurrencia de desarrollador:** cada tabla tiene una ocurrencia que empieza por `@` seguida del nombre de la tabla tal como se escribe: `@Empresa`, `@Trabajador`. No está relacionada con ninguna otra y solo la usa la presentación de desarrollador de esa tabla.
- **Colores:** todas las ocurrencias de una misma tabla llevan el mismo color, y cada tabla tiene un color distinto.
- **Orden en el gráfico:** tres columnas, de izquierda a derecha: ocurrencias de desarrollador, ocurrencias principales y ocurrencias relacionadas. Dentro de cada columna, de arriba abajo por orden alfabético.
- **Vista en el gráfico:** las ocurrencias de desarrollador, contraídas; las principales, con todos los campos; las relacionadas, solo con los campos de la relación.

## Layouts

- **Presentaciones de usuario:** el nombre de la tabla en plural, con su ortografía normal: `Empresas`, `Trabajadores`, `Productos`. Usan la ocurrencia principal de la tabla.
- **Presentaciones de desarrollador:** `@` seguido del nombre de la tabla en singular: `@Empresa`. Usan la ocurrencia de desarrollador de la misma tabla, `@Empresa`, y van en la carpeta de presentaciones `Developer`. Ver «Presentación de desarrollador» en `patterns.md`.
- **Presentaciones fijas:** `Inicio` y `Vacia`, ambas sobre la ocurrencia `GLOBAL`. Ver «Archivo nuevo» en `patterns.md`.

## Layout objects

- Todo objeto con nombre empieza por su tipo, en minúsculas, seguido de un punto y del nombre en minúsculas, con la segunda palabra y siguientes empezando por mayúscula: `field.direccion`, `wv.graficoPastel`, `text.etiquetaCampo`.
- Prefijos de tipo: `field` (campo), `text` (texto o etiqueta), `button` (botón), `bar` (barra de botones), `popover` (botón de ventana emergente), `portal` (portal), `tab` (control de pestañas), `slide` (control deslizante), `wv` (visualizador web), `chart` (gráfico), `group` (grupo), `rect` (rectángulo), `line` (línea), `image` (imagen).
- Solo se nombran los objetos a los que algo hace referencia: un guión, un `Ir a objeto`, un visualizador web o una llamada desde JavaScript.

## Scripts

- Los guiones que ejecuta un disparador empiezan por el nombre del disparador, en inglés y tal como lo escribe FileMaker, seguido de un espacio y de lo que hacen: `OnObjectModify Ir al producto relacionado según catálogo`, `OnObjectKeystroke Buscar según panel`.
- El resto de guiones sigue las normas básicas del ADK.

## Variables

- **Globales:** `$$` y el nombre todo en mayúsculas, sin separación entre palabras: `$$USUARIO`, `$$IDEMPRESA`.
- **Locales:** `$` y el nombre en minúsculas. Si tiene varias palabras, la segunda y siguientes empiezan por mayúscula: `$usuario`, `$fechaCreacion`.
- **Variables de cálculo** (las que define un `Let` o un `While`): empiezan por `~`, seguido del nombre en minúsculas y con la segunda palabra y siguientes empezando por mayúscula: `~total`, `~fechaInicio`. Así no se confunden con los campos ni con los parámetros.

## Custom functions

### Nombre

- Las funciones de una misma familia empiezan por un prefijo común en mayúsculas, seguido de un guion bajo y del nombre. Cada palabra del nombre empieza por mayúscula: `SVG_Lienzo`, `SVG_Anillo`, `SVG_GlifoCampana`.
- Las funciones de una familia van en una carpeta con el nombre del prefijo: `SVG`. Dentro, dos subcarpetas: `Auxiliares`, con las que solo sirven para que funcionen las demás, e `Iconos` (o el nombre de lo que produzca la familia), con las que se usan directamente en los cálculos de la solución.
- Los parámetros van en minúsculas. Si tienen varias palabras, la segunda y siguientes empiezan por mayúscula: `valores`, `colorHex`.
- Sin acentos ni eñes en nombres y parámetros. En los textos y comentarios se escribe con la ortografía normal.

### Cabecera

Toda función empieza con una cabecera de comentario en español, entre `/*` y `*/`. Las líneas de dentro no llevan asterisco delante. Los valores van sangrados con un tabulador.

```
/*
=====================================================
SVG_Anillo ( porcentaje ; color )

PARÁMETROS:
	porcentaje: el avance, de 0 a 100
	color: color del arco, en formato #RRGGBB

DEVUELVE:
	(texto) Un SVG con un anillo de progreso.

DEPENDENCIAS:
	SVG_Num (), SVG_Tinte (), SVG_Lienzo ()

NOTAS:
	Detrás del arco va una pista completa con el mismo color
	aclarado. Los valores fuera de 0–100 se recortan.

VERSIONES:
	2026-12-11 - Creada por Javier Durá.
=====================================================
*/
```

- **Primera línea útil:** el prototipo de la función, tal como se llama.
- **PARÁMETROS:** un parámetro por línea, con `nombre: descripción`. Sin parámetros, `ninguno`.
- **DEVUELVE:** el tipo entre paréntesis (`(texto)`, `(número)`, `(fecha)`…) y lo que devuelve.
- **DEPENDENCIAS:** las funciones personalizadas o plugins que usa, separados por comas y con `()` detrás. Si no usa ninguno, `ninguna`.
- **NOTAS:** limitaciones, valores especiales o la razón de una decisión. Puede quedar vacío.
- **VERSIONES:** una línea por cambio, la más reciente arriba, con el formato `AAAA-MM-DD - Qué cambió`. La primera es `AAAA-MM-DD - Creada por <autor>.`

### Cuerpo

- Una línea en blanco separa la cabecera del cálculo.
- Se sangra con tabuladores, uno por nivel.
- Todas las variables de `Let` y `While` llevan `~`: `~p`, `~angulo`, `~linea`.
- En `Let` y `While`, una variable por línea, con el `;` al final de la línea.
- En archivos con coma decimal, los literales decimales del cálculo se escriben como fracción (`8 / 10`, no `0,8`). Los decimales que van dentro de una cadena de texto, como las coordenadas de un SVG, llevan punto.

### Vocabulario

- No se usa «sparkline». En los textos se escribe «minigráfico»; en nombres de funciones, campos y fórmulas, `minigrafico` (por ejemplo, `SVG_Minigrafico`).
