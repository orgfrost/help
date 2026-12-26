# Supprimer des instantanés

Supprimez les instantanés dont vous n'avez pas besoin, un par un ou automatiquement, pour libérer de l'espace dans votre stockage.

> La suppression d'un instantané est définitive. Les fichiers qui ne se trouvent que dans celui-ci sont perdus pour de bon.

## Supprimer un instantané

Trouvez son identifiant avec `frost status --all`, puis lancez :

```sh
frost delete maple-absurd-3f1c
```

Frost liste ce qui part, l'espace que cela libère et ce que vous devez savoir, par exemple si un instantané vient d'un autre ordinateur. Puis il demande :

```text
┌  delete  sftp://me@nas.local/~/frost
│
│  maple-absurd-3f1c  2026-10-08 09:17  2.1 GB
│
│  frees        about 14.2 MB, the data no other snapshot uses
│
│  Delete 1 snapshot? This can't be undone. [y/N]
```

- Vous pouvez indiquer plusieurs instantanés à la fois, et ne taper que le début d'un identifiant.
- `latest` et les moments comme `yesterday` ne fonctionnent pas ici, car ils désignent un instantané différent d'un jour à l'autre.
- `--dry-run` montre la même chose sans rien supprimer, et `--yes` évite la question.

Dans [le navigateur d'instantanés](#snapshot-browser), mettez un instantané en surbrillance et appuyez sur `[x]`.

## L'espace libéré

Les instantanés partagent leurs blocs. En supprimer un ne libère donc que les données qu'aucun autre n'utilise, ce qui peut être bien moins que la taille de l'instantané. Vos autres instantanés restent complets.

La taille affichée par Frost est une estimation avant compression. Votre stockage peut mettre un moment à montrer l'espace comme libre.

## Supprimer automatiquement les anciens instantanés

Indiquez à Frost pendant combien de jours, de semaines et de mois garder un instantané :

```sh
frost config set keep.daily 7
frost config set keep.weekly 4
frost config set keep.monthly 12
```

Après chaque sauvegarde, Frost garde alors l'instantané le plus récent de chacun des 7 derniers jours, des 4 dernières semaines et des 12 derniers mois, et supprime les autres instantanés de cet ordinateur. Les trois valent `0` au départ, ce qui garde tout.

- Un instantané reste si l'un des trois le garde.
- Tout ce qui date des dernières 24 heures reste, ainsi que l'instantané le plus récent.
- Seuls comptent les jours, les semaines et les mois qui ont un instantané. Un ordinateur éteint pendant un mois ne perd donc pas son historique. Les semaines commencent le lundi.
- Les instantanés de dossiers différents sont comptés séparément. Une sauvegarde faite sans un disque débranché ne remplace jamais une sauvegarde complète.
- Les instantanés des autres ordinateurs ne sont pas touchés. Faites ce réglage sur chaque ordinateur.

Pour voir quels instantanés la prochaine sauvegarde supprimerait :

```sh
frost backup --dry-run
```

Une sauvegarde qui échoue, ou dont la vérification par échantillonnage trouve un nouveau problème, ne supprime rien.

## Plusieurs ordinateurs

Tout ordinateur qui partage le stockage peut supprimer n'importe quel instantané. Frost vous prévient quand l'un d'eux ne vient pas de l'ordinateur que vous utilisez. Une suppression ne peut pas avoir lieu pendant qu'un autre ordinateur sauvegarde, et une sauvegarde planifiée attend la fin d'une suppression.

Mettez Frost à jour sur chaque ordinateur avant de supprimer le premier instantané, et laissez se terminer toute sauvegarde en cours. Ensuite, Frost v0.1.0 ne peut plus ouvrir le stockage. Il affiche « repository format v3 isn't supported by this Frost » jusqu'à sa mise à jour.

## Si une suppression s'arrête

Relancez la même commande. L'instantané quitte la liste en premier, donc un instantané à moitié supprimé n'a jamais l'air de fonctionner encore. Si vous n'y revenez pas, la suppression suivante la termine.

Si Frost affiche « the file list of snapshot ... is missing or damaged », il ne peut pas savoir de quelles données cet instantané a besoin, et ne supprime donc rien. Un tel instantané ne peut plus être restauré. Supprimez-le aussi, dans la même commande.
