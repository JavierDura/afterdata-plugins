# Normas FileMaker de Afterdata

Paquete de normas para el Claris FileMaker Agentic Development Kit (ADK). Contiene las convenciones de nomenclatura y diseño que Afterdata usa en sus soluciones FileMaker, para que el agente de IA las aplique al crear tablas, campos, presentaciones y guiones.

Contiene las normas del curso «Desarrollo agéntico con FileMaker» y añade las de variables de cálculo y funciones personalizadas. También cambia la forma de usarlo: en lugar de copiar los archivos en cada proyecto, el paquete se instala una vez en el ordenador y cada proyecto lo declara.

## Qué contiene

```text
afterdata-plugins/
├── .claude-plugin/marketplace.json     catálogo que Claude Code lee para instalar
└── afterdata-filemaker-standards/
    ├── .claude-plugin/plugin.json      datos y versión del plugin
    ├── .claude-plugin/META.json        nombre del paquete: afterdata
    └── standards/
        ├── naming.md                   cómo se llaman las cosas
        ├── patterns.md                 qué debe existir y con qué forma
        └── advisory.md                 recomendaciones que solo se citan al revisar
```

## ¿Paquete o archivos en el proyecto?

| | Archivos en `.adk/standards/` | Este paquete |
|---|---|---|
| Herramienta de IA | Cualquiera compatible con el ADK | Solo Claude Code |
| Instalación | Ninguna: se copian tres archivos | Dos comandos, una vez por ordenador |
| Varios proyectos | Una copia en cada proyecto | Un solo paquete para todos |
| Cambiar una norma | Se edita el archivo y se aplica al momento | Hay que publicar una versión nueva |

Si trabajas en pocos proyectos o no usas Claude Code, copia los tres archivos de `standards/` en la carpeta `.adk/standards/` de tu proyecto y no necesitas nada más.

## Requisitos

- FileMaker Pro 26.1.2 o posterior con el ADK 0.18 o posterior
- Claude Code (en el terminal o en la pestaña de código de Claude Desktop)

## Instalar

Una sola vez en cada ordenador. Sustituye `<ruta-o-url>` por la carpeta `afterdata-plugins` o por la dirección del repositorio:

```bash
claude plugin marketplace add <ruta-o-url>
claude plugin install afterdata-filemaker-standards@afterdata-plugins
```

Dentro de una conversación de Claude Code, los mismos comandos empiezan por `/plugin` en lugar de `claude plugin`.

Comprueba que el ADK lo ve:

```bash
adk standards list
```

Debe aparecer una línea con `afterdata`.

> **Si el terminal no encuentra `adk`**, no está en el PATH. Usa la ruta completa:
> - macOS: `"$HOME/Library/Application Support/ADK/bin/adk"`
> - Windows (PowerShell): `& "$env:LOCALAPPDATA\ADK\bin\adk.exe"`

## Usarlo en un proyecto

Pide al agente, en una conversación abierta en la carpeta del proyecto:

```text
Declara el paquete de normas afterdata en este proyecto y comprueba con adk standards que se aplica.
```

O hazlo tú en el terminal, desde la carpeta del proyecto:

```bash
adk standards use afterdata
adk standards
```

El comando añade `"standards": { "pack": "afterdata" }` al `adk.json` del proyecto. No hace falta editarlo a mano.

Hazlo antes de crear nada en el archivo: las normas solo se aplican a lo que se crea después.

Para dejar de usarlo: `adk standards use --none`.

## Cómo se combinan las normas

El agente aplica tres capas, en este orden:

1. **Base:** las normas generales del ADK. Siempre se aplican.
2. **Paquete:** este, si el proyecto lo declara.
3. **Proyecto:** los archivos de `.adk/standards/` del proyecto, si existen.

Cada capa gana solo donde dice algo:

- `naming.md` se combina regla a regla.
- `patterns.md` sustituye secciones enteras con el mismo título.
- `advisory.md` nunca se aplica al construir. El agente lo cita al revisar.

Así puedes usar este paquete y cambiar una sola norma en un proyecto concreto. Por ejemplo, un `naming.md` del proyecto que diga «las tablas van en plural» conserva todo lo demás del paquete.

## Actualizar

Cuando haya una versión nueva:

```bash
claude plugin marketplace update afterdata-plugins
claude plugin update afterdata-filemaker-standards@afterdata-plugins
```

`adk standards list` muestra la versión instalada.

## Usarlo como plantilla para tus propias normas

Puedes partir de este paquete para crear el tuyo. Copia la carpeta `afterdata-plugins` con otro nombre y pide al agente:

```text
He copiado afterdata-plugins como plantilla. Conviértela en mi propio paquete
de normas llamado «miempresa»: renombra las carpetas, cambia los nombres en
META.json, plugin.json y marketplace.json, quita las referencias a Afterdata,
vuelve a la versión 0.1.0 y valida los dos manifiestos con claude plugin validate.
No instales nada todavía.
```

Después adapta los tres archivos de `standards/` a tu forma de trabajar. Instálalo con los nombres nuevos.

Al publicar cambios en tu paquete, sube siempre `version` en `plugin.json`. Si no lo haces, la actualización no llega: el ADK lee la copia instalada, no tu carpeta.

No uses el nombre `afterdata` para tu paquete: chocaría con este si tienes los dos instalados.

## Condiciones de uso

Puedes usar estas normas y adaptarlas en tus propios proyectos y en los de tus clientes. No está permitido redistribuir este paquete ni publicarlo como propio.

## Aviso

Preparado con la Developer Preview del ADK (versión 0.18). El funcionamiento de los paquetes de normas puede cambiar en la versión final.

© Afterdata, 2027 · afterdata.es
