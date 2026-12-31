# Recomendaciones de Afterdata

Buenas prácticas que el agente cita al revisar un archivo, nunca al construir. Un archivo que no sigue alguna de ellas no está mal: merece una frase en la revisión y nada más. Si una recomendación debe cumplirse siempre, pásala a `naming.md` o a `patterns.md`.

## Guidelines

### Seguridad y datos

- No guardes claves de API, contraseñas ni tokens en campos de texto, en variables globales ni escritos dentro de guiones o cálculos: el agente y cualquiera con acceso total los puede leer.
- Trabaja en copias con datos ficticios. Si un archivo de desarrollo contiene datos reales de clientes, señálalo.
- Si un guión se ejecuta con privilegios de acceso total, indícalo en las Notas de su cabecera y explica por qué lo necesita.
- Retira las cuentas creadas para el ADK cuando termine el proyecto.

### Guiones

- Un guión de más de 100 pasos suele hacer demasiadas cosas: valora dividirlo en subguiones.
- Pasa los parámetros y los resultados en JSON, aunque solo haya un valor.
- Comprueba el error justo después del paso que puede fallar, no al final del guión.
- En bucles que recorren muchos registros, congela la ventana antes de empezar.
- Ten en cuenta el separador decimal al convertir los números que devuelve ExecuteSQL: los devuelve con punto.
- Los nombres de tablas y campos escritos como texto dentro de ExecuteSQL no se actualizan al renombrar. Si un guión los usa, menciónalo en Dependencias.

### Esquema

- Pon un comentario en cada campo de cálculo que no se entienda por su nombre.
- Evita los cálculos no almacenados en listas con muchos registros: ralentizan la presentación.
- Activa la eliminación de registros relacionados solo en tablas que dependen por completo de su tabla principal, como `LineaPedido` respecto a `Pedido`.

### Presentaciones

- Pon una etiqueta de ayuda (tooltip) en cada botón.
- Si la solución se va a usar en iPad, comprueba la presentación en FileMaker Go: pantalla, uso táctil y memoria.
- Haz las acciones que afectan a varios registros en un guión, no desde un botón con un único paso.

### Documentación

- Registra qué ha cambiado y por qué: en las Notas de la cabecera del guión o en un archivo de cambios del proyecto.
