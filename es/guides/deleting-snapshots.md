# Borrar instantáneas

Borra las instantáneas que no necesites, una a una o de forma automática, para liberar espacio en tu almacenamiento.

> Borrar una instantánea no se puede deshacer. Los archivos que solo están en ella se pierden para siempre.

## Borrar una instantánea

Busca su ID con `frost status --all` y ejecuta:

```sh
frost delete maple-absurd-3f1c
```

Frost enumera lo que se va, cuánto espacio se libera y todo lo que debas saber, como que una instantánea sea de otro equipo. Después pregunta:

```text
┌  delete  sftp://me@nas.local/~/frost
│
│  maple-absurd-3f1c  2026-10-08 09:17  2.1 GB
│
│  frees        about 14.2 MB, the data no other snapshot uses
│
│  Delete 1 snapshot? This can't be undone. [y/N]
```

- Puedes indicar varias instantáneas a la vez y escribir solo el principio de un ID.
- `latest` y los momentos como `yesterday` no sirven aquí, porque de un día para otro señalan instantáneas distintas.
- `--dry-run` muestra lo mismo sin borrar nada, y `--yes` omite la pregunta.

En [el explorador de instantáneas](#snapshot-browser), resalta una instantánea y pulsa `[x]`.

## Cuánto espacio se libera

Las instantáneas comparten fragmentos, así que al borrar una solo se liberan los datos que ninguna otra usa. Puede ser mucho menos que el tamaño de la instantánea. Las demás siguen completas.

El tamaño que muestra Frost es una estimación antes de comprimir. Tu almacenamiento puede tardar un rato en mostrar el espacio como libre.

## Borrar instantáneas antiguas automáticamente

Dile a Frost durante cuántos días, semanas y meses conservar una instantánea:

```sh
frost config set keep.daily 7
frost config set keep.weekly 4
frost config set keep.monthly 12
```

A partir de entonces, después de cada copia, Frost conserva la instantánea más reciente de cada uno de los últimos 7 días, 4 semanas y 12 meses, y borra las demás de este equipo. Los tres valores empiezan en `0`, que lo conserva todo.

- Una instantánea se queda si la conserva cualquiera de los tres.
- Se queda todo lo de las últimas 24 horas, y también la instantánea más reciente.
- Solo cuentan los días, semanas y meses con alguna instantánea, así que un equipo que estuvo apagado un mes no pierde su historial. Las semanas empiezan el lunes.
- Las instantáneas de carpetas distintas se cuentan por separado. Una copia hecha con un disco desconectado nunca sustituye a una completa.
- Las instantáneas de otros equipos no se tocan. Configúralo en cada equipo.

Para ver qué instantáneas borraría la próxima copia:

```sh
frost backup --dry-run
```

Una copia que falla, o cuya comprobación aleatoria encuentra un problema nuevo, no borra nada.

## Varios equipos

Cualquier equipo que comparta el almacenamiento puede borrar cualquier instantánea. Frost avisa cuando una no es del equipo que estás usando. No se puede borrar mientras otro equipo hace una copia, y una copia programada espera a que termine el borrado.

Actualiza Frost en todos los equipos antes de borrar la primera instantánea y deja que termine cualquier copia en marcha. Después, Frost v0.1.0 no puede abrir el almacenamiento. Dice "repository format v3 isn't supported by this Frost" hasta que se actualiza.

## Si un borrado se detiene

Ejecuta de nuevo el mismo comando. La instantánea sale de la lista en primer lugar, así que una a medio borrar nunca parece seguir sirviendo. Si no vuelves a ella, el siguiente borrado la termina.

Si Frost dice "the file list of snapshot ... is missing or damaged", no puede saber qué datos necesita esa instantánea, así que no borra nada. Una instantánea así ya no se puede restaurar. Bórrala también, en el mismo comando.
