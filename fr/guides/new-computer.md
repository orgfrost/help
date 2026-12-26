# Récupérer sur un nouvel ordinateur

Si votre ordinateur est perdu, cassé ou remplacé, vous pouvez récupérer vos fichiers sur un autre.

## Ce qu'il vous faut

- Votre phrase de récupération de 24 mots.
- Les informations de votre stockage : l'adresse SSH et le dossier de votre serveur, votre disque, votre clé d'accès Permafrost, ou le nom et les clés d'accès de votre bucket.

Si vous avez encore l'ancien ordinateur, `frost key show` affiche la phrase.

## Étapes

1. [Installez Frost](#installing) sur le nouvel ordinateur.
2. Lancez `frost init` et choisissez le même stockage, avec les mêmes informations qu'avant.
3. L'assistant trouve vos sauvegardes et demande leur phrase de récupération. Tapez les 24 mots.
4. Choisissez les dossiers à sauvegarder sur cet ordinateur, la liste d'exclusions et la planification, puis vérifiez et enregistrez.
5. Restaurez vos fichiers avant la première sauvegarde de cet ordinateur :

```sh
frost restore latest --to ~
```

Cette commande restaure votre instantané le plus récent dans un nouveau dossier `frost-restore-<id>` de votre dossier personnel, organisé comme les dossiers d'origine. Si les deux ordinateurs sont du même type, vous pouvez n'en restaurer qu'une partie en ajoutant les chemins tels qu'ils étaient sur l'ancien ordinateur, comme `/Users/you/Documents`.

Pour choisir quoi restaurer depuis un ordinateur d'un autre type, comme un instantané de Mac sur Windows, utilisez le navigateur d'instantanés. Lancez `frost browse`, sélectionnez ce que vous voulez, appuyez sur `[r]`, puis choisissez « New folder elsewhere ».

Utilisez `--to` plutôt que `--beside` ou `--overwrite`. `--beside` exige que les dossiers d'origine existent sur cet ordinateur, et `--overwrite` exige un instantané du même type d'ordinateur : macOS et Linux, ou Windows.

> Restaurez avant que cet ordinateur fasse sa première sauvegarde. Ensuite, `latest` désigne les instantanés de cet ordinateur. Si c'est déjà fait, lancez `frost status` pour trouver le nom de votre ancien ordinateur et ajoutez `--computer <name>`, ou restaurez l'ancien instantané par son identifiant.

## Deux ordinateurs, un seul stockage

Deux ordinateurs peuvent sauvegarder vers le même stockage avec la même phrase de récupération. Leurs instantanés partagent une même liste, et les données que les deux possèdent ne sont stockées qu'une fois.

`latest` et les dates comme `yesterday` désignent les instantanés de l'ordinateur que vous utilisez. Pour restaurer depuis l'autre, ajoutez son nom :

```sh
frost restore latest --computer laptop --to ~/Desktop
```

Un nouvel ordinateur qui n'a pas encore fait de sauvegarde utilise les instantanés de l'autre. S'il y en a plusieurs, Frost vous demande d'en nommer un.

`frost status` et le navigateur d'instantanés indiquent quel ordinateur a pris chaque instantané. Frost distingue les ordinateurs par leur nom, donc donnez à chacun un nom différent. Windows et WSL sur un même PC portent généralement le même nom.

Chacun des deux ordinateurs peut supprimer n'importe quel instantané, alors vérifiez d'abord le nom de l'ordinateur. Avant la première suppression, mettez Frost à jour sur les deux. Voir [Supprimer des instantanés](#deleting-snapshots).

## Si vous avez perdu la phrase

Si l'ancien ordinateur fonctionne encore, lancez `frost key show` dessus. Si vous avez perdu à la fois la phrase et l'ordinateur, personne ne peut déchiffrer vos sauvegardes. Voir [Votre phrase de récupération](#recovery-phrase).
