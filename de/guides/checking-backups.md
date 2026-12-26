# Backups prüfen

Frost prüft deine Backups laufend, und `frost status` zeigt dir, wie es um sie steht.

## frost status

```sh
frost status
```

```text
┌  Frost  v0.1.0  sftp://me@nas.local/~/frost  key 6f154dc10058
│
│  last backup  ok 2h ago  maple-absurd-3f1c
│  next backup  ~in 4h  6h via launchd
│  health       ok 21 objects checked 2h ago
│  updates      automatic
│  protected    1,204 files, 2.1 GB, in 3 snapshots
│  storage      1.2 TB of 4 TB used
│
├  snapshots
│
│  snapshot             taken                  files         size          new
│  maple-absurd-3f1c    2026-10-08 09:17       1,204       2.1 GB      14.2 MB
│  orbit-velvet-a02e    2026-10-08 03:17       1,201       2.1 GB       3.6 MB
│  canyon-pilot-77b9    2026-10-07 21:17       1,198       2.1 GB       2.1 GB
└
```

Die erste Zeile zeigt die Version von Frost, deinen Speicher und den Fingerabdruck deines Schlüssels. Die Zeilen darunter zeigen:

| Zeile | Inhalt |
| --- | --- |
| last backup | Wann das letzte Backup lief und ob es geklappt hat. „ok, but“ listet Ordner, die nicht gefunden wurden, Einträge, die sich nicht lesen ließen, und belegte Dateien, die ihre vorherige Kopie behalten haben |
| next backup | Wann das nächste automatische Backup fällig ist, oder dass automatische Backups aus sind |
| health | Das Ergebnis der letzten Stichprobenprüfung |
| updates | Ob Updates automatisch laufen und ob eine neue Version erschienen ist |
| protected | Dateien und Größe des neuesten Snapshots und wie viele Snapshots du hast. Teilen sich mehrere Computer den Speicher, zählt nur dieser |
| keeping | Wie viele tägliche, wöchentliche und monatliche Snapshots Frost behält, wenn du das [eingerichtet](#deleting-snapshots) hast |
| storage | Wie viel von deinem Speicher belegt ist: bei Permafrost gemessen am Limit des Kontos, bei einem eigenen Server oder lokalen Laufwerk an der Festplatte. Eine Warnung, etwa bei fast vollem Speicher, steht davor |
| missing | Snapshots, die dieser Computer kannte, die aber nicht mehr im Speicher liegen |

Die Liste zeigt deine 10 neuesten Snapshots. Die Spalte `new` gibt an, wie viele neue Daten jeder hinzugefügt hat. Teilen sich mehrere Computer den Speicher, zeigt die Spalte `computer`, welcher den Snapshot erstellt hat. Um alle aufzulisten:

```sh
frost status --all
```

Eine Zeile `scheduled` erscheint, wenn das letzte geplante Backup fehlgeschlagen ist, bevor es deine Backups erreicht hat, zusammen mit dem Grund.

Für Skripte und Überwachungswerkzeuge gibt dieser Befehl dieselben Angaben als JSON aus, mit allen Snapshots:

```sh
frost status --json
```

Die [CLI-Referenz](https://github.com/orgfrost/frost/blob/main/docs/CLI.md#json-output) listet die Felder auf.

## Die Stichprobenprüfung

Nach jedem Backup, das einen Snapshot speichert, lädt Frost eine zufällige Stichprobe von Blöcken herunter, entschlüsselt jeden und prüft, ob er zu seiner ID passt. Außerdem lädt es die Dateiliste des neuesten Snapshots und prüft, ob es jeden Block kennt, den diese braucht. Nach einem Backup ohne Neues wiederholt Frost die Prüfung nur, wenn die letzte älter als einen Tag ist oder ein Problem gefunden hat.

Die Stichprobe umfasst standardmäßig 20 Blöcke. Eine größere Stichprobe findet mehr Probleme, lädt aber mehr herunter:

```sh
frost config set verify.sample 50
```

`0` schaltet die Stichprobenprüfung aus.

## Jetzt prüfen

```sh
frost status --verify
```

Das startet eine neue Stichprobenprüfung und vergleicht zusätzlich frosts lokale Liste deiner Blöcke mit allem, was in deinem Speicher liegt. Auch bei `verify.sample` auf `0` prüft es 20 Blöcke. Schlägt die Prüfung fehl, endet der Befehl mit `1`. Du kannst ihn also aus deinem eigenen Zeitplaner starten und in einem anderen Rhythmus prüfen als sichern.

## Wenn eine Prüfung fehlschlägt

Die Zeile health listet auf, was fehlgeschlagen ist. Meist heißt das, dass dein Speicher Blöcke verloren oder beschädigt hat.

1. Führ `frost backup` aus. Jeder fehlende oder beschädigte Block, dessen Daten noch auf deinem Computer liegen, wird erneut hochgeladen.
2. Führ `frost status --verify` aus, um noch einmal zu prüfen.

Daten, die nicht mehr auf deinem Computer liegen, lassen sich nicht erneut hochladen, und ältere Snapshots, die sie brauchen, lassen sich nicht vollständig wiederherstellen. Jede weitere Prüfung meldet diese Blöcke, bis wieder eine intakte Kopie da ist. Sie erscheinen als Warnung, spätere Backups schlagen deshalb nicht fehl. Beschaffe eine aus den eigenen Sicherungen deines Speichers oder aus einer unabhängigen Kopie und prüfe erneut.

## Fehlende Snapshots

Verschwinden Snapshots aus dem Speicher, die dieser Computer kannte, meldet `frost status` das einmal. Snapshots, die auf irgendeinem Computer mit Frost gelöscht wurden, zählen nicht dazu. Hast du deine Backups verschoben, verweise Frost auf den neuen Ort. Siehe [Backups verschieben](#moving-backups). Andernfalls hat etwas anderes als Frost sie aus deinem Speicher gelöscht.

> Eine Stichprobenprüfung prüft nur einen Teil deiner Backups. Sie findet Probleme früh, kann aber nicht beweisen, dass sich jeder Snapshot wiederherstellen lässt. Für Dateien, die du auf keinen Fall verlieren darfst, halte zusätzlich ein zweites, unabhängiges Backup vor.
