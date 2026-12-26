# Recuperar en un equipo nuevo

Si tu equipo se pierde, se estropea o lo cambias por otro, puedes recuperar tus archivos en uno distinto.

## Qué necesitas

- Tu frase de recuperación de 24 palabras.
- Los datos de tu almacenamiento: la dirección SSH y la carpeta de tu servidor, tu disco, tu clave de acceso de Permafrost, o el nombre y las claves de acceso de tu bucket.

Si todavía tienes el equipo antiguo, `frost key show` te muestra la frase.

## Pasos

1. [Instala Frost](#installing) en el equipo nuevo.
2. Ejecuta `frost init` y elige el mismo almacenamiento, con los mismos datos que antes.
3. El asistente encuentra tus copias y te pide su frase de recuperación. Escribe las 24 palabras.
4. Elige las carpetas que quieres respaldar en este equipo, la lista de exclusiones y la programación, y luego revisa y guarda.
5. Restaura tus archivos antes de la primera copia de este equipo:

```sh
frost restore latest --to ~
```

Esto restaura tu instantánea más reciente en una carpeta nueva `frost-restore-<id>` dentro de tu carpeta de inicio, organizada como las carpetas originales. Si los dos equipos son del mismo tipo, puedes restaurar solo una parte añadiendo las rutas tal como eran en el equipo antiguo, como `/Users/you/Documents`.

Para elegir qué restaurar de un equipo de otro tipo, como una instantánea de un Mac en Windows, usa el explorador de instantáneas. Ejecuta `frost browse`, selecciona lo que quieras, pulsa `[r]` y elige "New folder elsewhere".

Usa `--to` y no `--beside` ni `--overwrite`. `--beside` necesita que las carpetas originales existan en este equipo, y `--overwrite` necesita una instantánea del mismo tipo de equipo: macOS y Linux, o Windows.

> Restaura antes de que este equipo haga su primera copia. Después, `latest` se refiere a las instantáneas de este equipo. Si eso ya ha pasado, ejecuta `frost status` para ver el nombre de tu equipo antiguo y añade `--computer <name>`, o restaura la instantánea antigua por su ID.

## Dos equipos, un almacenamiento

Dos equipos pueden hacer copias en el mismo almacenamiento con la misma frase de recuperación. Sus instantáneas comparten una sola lista, y los datos que tienen los dos se guardan una sola vez.

`latest` y las fechas como `yesterday` se refieren a las instantáneas del equipo que estás usando. Para restaurar desde el otro, añade su nombre:

```sh
frost restore latest --computer laptop --to ~/Desktop
```

Un equipo nuevo que todavía no ha hecho ninguna copia usa las instantáneas del otro. Si hay varios, Frost te pide que indiques uno.

`frost status` y el explorador de instantáneas muestran qué equipo tomó cada una. Frost distingue los equipos por su nombre, así que ponle uno distinto a cada uno. Windows y WSL en el mismo PC suelen compartir nombre.

Cualquiera de los dos equipos puede borrar cualquier instantánea, así que fíjate antes en el nombre del equipo. Antes del primer borrado, actualiza Frost en los dos. Consulta [Borrar instantáneas](#deleting-snapshots).

## Si has perdido la frase

Si el equipo antiguo todavía funciona, ejecuta `frost key show` en él. Si has perdido la frase y también el equipo, nadie puede descifrar tus copias. Consulta [Tu frase de recuperación](#recovery-phrase).
