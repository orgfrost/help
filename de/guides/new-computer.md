# Auf einem neuen Computer wiederherstellen

Wenn dein Computer verloren geht, kaputtgeht oder ersetzt wird, kannst du deine Dateien auf einem anderen zurückholen.

## Was du brauchst

- Deine Wiederherstellungsphrase aus 24 Wörtern.
- Die Angaben zu deinem Speicher: die SSH-Adresse und den Ordner deines Servers, dein Laufwerk, deinen Permafrost-Zugriffsschlüssel oder den Namen und die Zugriffsschlüssel deines Buckets.

Hast du den alten Computer noch, zeigt `frost key show` die Phrase an.

## Schritte

1. [Installiere Frost](#installing) auf dem neuen Computer.
2. Starte `frost init` und wähle denselben Speicher mit denselben Angaben wie vorher.
3. Die Einrichtung findet deine Backups und fragt nach ihrer Wiederherstellungsphrase. Gib alle 24 Wörter ein.
4. Wähle die Ordner, die auf diesem Computer gesichert werden sollen, die Ausschlussliste und den Zeitplan, prüf alles und speichere.
5. Stell deine Dateien wieder her, bevor dieser Computer sein erstes Backup macht:

```sh
frost restore latest --to ~
```

Damit landet dein neuester Snapshot in einem neuen Ordner `frost-restore-<id>` in deinem Benutzerordner, aufgebaut wie die ursprünglichen Ordner. Sind beide Computer von derselben Art, kannst du auch nur einen Teil wiederherstellen, indem du die Pfade so angibst, wie sie auf dem alten Computer lauteten, etwa `/Users/you/Documents`.

Um auszuwählen, was du von einer anderen Art Computer wiederherstellst, etwa einen Mac-Snapshot unter Windows, nimm den Snapshot-Browser. Starte `frost browse`, wähle aus, was du willst, drück `[r]` und wähle dann „New folder elsewhere“.

Nimm `--to` statt `--beside` oder `--overwrite`. `--beside` setzt voraus, dass die ursprünglichen Ordner auf diesem Computer existieren, und `--overwrite` braucht einen Snapshot von derselben Art Computer, also macOS und Linux oder Windows.

> Stell wieder her, bevor dieser Computer sein erstes Backup macht. Danach bezeichnet `latest` die eigenen Snapshots dieses Computers. Ist das schon passiert, such mit `frost status` den Namen deines alten Computers heraus und füge `--computer <name>` hinzu, oder stell den alten Snapshot über seine ID wieder her.

## Zwei Computer, ein Speicher

Zwei Computer können mit derselben Wiederherstellungsphrase in denselben Speicher sichern. Ihre Snapshots stehen in einer gemeinsamen Liste, und Daten, die beide haben, werden nur einmal gespeichert.

`latest` und Zeitangaben wie `yesterday` beziehen sich auf Snapshots des Computers, den du gerade benutzt. Um vom anderen wiederherzustellen, füge seinen Namen hinzu:

```sh
frost restore latest --computer laptop --to ~/Desktop
```

Ein neuer Computer, der noch kein Backup gemacht hat, verwendet die Snapshots des anderen. Gibt es mehrere andere, bittet Frost dich, einen zu nennen.

`frost status` und der Snapshot-Browser zeigen, welcher Computer welchen Snapshot erstellt hat. Frost unterscheidet Computer am Namen, also gib jedem einen eigenen. Windows und WSL auf demselben PC haben meist denselben Namen.

Jeder der beiden Computer kann jeden Snapshot löschen, also achte vorher auf den Namen des Computers. Aktualisiere Frost vor der ersten Löschung auf beiden. Siehe [Snapshots löschen](#deleting-snapshots).

## Wenn die Phrase verloren ist

Funktioniert der alte Computer noch, führ dort `frost key show` aus. Sind Phrase und Computer beide weg, kann niemand deine Backups entschlüsseln. Siehe [Deine Wiederherstellungsphrase](#recovery-phrase).
