# Snapshots löschen

Lösch Snapshots, die du nicht brauchst, einzeln oder automatisch, und schaff so Platz in deinem Speicher.

> Einen Snapshot zu löschen lässt sich nicht rückgängig machen. Dateien, die nur in diesem Snapshot stecken, sind endgültig weg.

## Einen Snapshot löschen

Such mit `frost status --all` seine ID heraus und führ dann aus:

```sh
frost delete maple-absurd-3f1c
```

Frost listet auf, was verschwindet, wie viel Platz das freigibt und was du sonst wissen solltest, etwa dass ein Snapshot von einem anderen Computer stammt. Dann fragt es:

```text
┌  delete  sftp://me@nas.local/~/frost
│
│  maple-absurd-3f1c  2026-10-08 09:17  2.1 GB
│
│  frees        about 14.2 MB, the data no other snapshot uses
│
│  Delete 1 snapshot? This can't be undone. [y/N]
```

- Du kannst mehrere Snapshots auf einmal angeben und nur den Anfang einer ID eintippen.
- `latest` und Zeiten wie `yesterday` funktionieren hier nicht, weil sie von einem Tag auf den anderen einen anderen Snapshot meinen.
- `--dry-run` zeigt dasselbe, ohne etwas zu löschen, und `--yes` überspringt die Frage.

Im [Snapshot-Browser](#snapshot-browser) markierst du einen Snapshot und drückst `[x]`.

## Wie viel Platz das freigibt

Snapshots teilen sich Blöcke. Einen zu löschen gibt deshalb nur die Daten frei, die kein anderer Snapshot nutzt. Das kann viel weniger sein als die Größe des Snapshots. Deine anderen Snapshots bleiben vollständig.

Die Größe, die Frost anzeigt, ist eine Schätzung vor der Komprimierung. Es kann eine Weile dauern, bis dein Speicher den Platz als frei anzeigt.

## Alte Snapshots automatisch löschen

Sag Frost, für wie viele Tage, Wochen und Monate es Snapshots behalten soll:

```sh
frost config set keep.daily 7
frost config set keep.weekly 4
frost config set keep.monthly 12
```

Nach jedem Backup behält Frost dann den neuesten Snapshot von jedem der letzten 7 Tage, 4 Wochen und 12 Monate und löscht die übrigen dieses Computers. Alle drei stehen anfangs auf `0`, dann bleibt alles erhalten.

- Ein Snapshot bleibt, wenn ihn eine der drei Einstellungen behält.
- Alles aus den letzten 24 Stunden bleibt, ebenso der neueste Snapshot.
- Nur Tage, Wochen und Monate mit einem Snapshot zählen. Ein Computer, der einen Monat aus war, verliert also seinen Verlauf nicht. Wochen beginnen am Montag.
- Snapshots verschiedener Ordner werden getrennt gezählt. Ein Backup, bei dem ein Laufwerk nicht angeschlossen war, ersetzt nie ein vollständiges.
- Snapshots anderer Computer bleiben unberührt. Stell das auf jedem Computer ein.

So siehst du, welche Snapshots das nächste Backup löschen würde:

```sh
frost backup --dry-run
```

Ein Backup, das fehlschlägt oder bei dem die Stichprobenprüfung ein neues Problem findet, löscht nichts.

## Mehrere Computer

Jeder Computer, der sich den Speicher teilt, kann jeden Snapshot löschen. Frost sagt dir, wenn einer nicht von dem Computer stammt, den du gerade nutzt. Solange ein anderer Computer ein Backup erstellt, lässt sich nichts löschen, und ein geplantes Backup wartet, bis eine Löschung fertig ist.

Aktualisiere Frost auf jedem Computer, bevor du den ersten Snapshot löschst, und lass laufende Backups zu Ende gehen. Danach kann Frost v0.1.0 den Speicher nicht mehr öffnen. Es meldet „repository format v3 isn't supported by this Frost“, bis es aktualisiert ist.

## Wenn eine Löschung abbricht

Führ denselben Befehl noch einmal aus. Der Snapshot verschwindet zuerst aus der Liste, ein halb gelöschter sieht also nie so aus, als würde er noch funktionieren. Kommst du nicht darauf zurück, schließt die nächste Löschung sie ab.

Meldet Frost „the file list of snapshot ... is missing or damaged“, kann es nicht feststellen, welche Daten dieser Snapshot braucht, und löscht deshalb nichts. So ein Snapshot lässt sich nicht mehr wiederherstellen. Lösch ihn im selben Befehl mit.
