# Deleting snapshots

Delete snapshots you don't need, one by one or automatically, to free space in your storage.

> Deleting a snapshot can't be undone. Files that are only in that snapshot are gone for good.

## Delete a snapshot

Find its ID with `frost status --all`, then run:

```sh
frost delete maple-absurd-3f1c
```

Frost lists what goes, how much space that frees and anything you should know, like a snapshot from another computer. Then it asks:

```text
┌  delete  sftp://me@nas.local/~/frost
│
│  maple-absurd-3f1c  2026-10-08 09:17  2.1 GB
│
│  frees        about 14.2 MB, the data no other snapshot uses
│
│  Delete 1 snapshot? This can't be undone. [y/N]
```

- You can name several snapshots at once, and type just the start of an ID.
- `latest` and times like `yesterday` don't work here, because they mean a different snapshot from one day to the next.
- `--dry-run` shows the same without deleting anything, and `--yes` skips the question.

In the [snapshot browser](#snapshot-browser), highlight a snapshot and press `[x]`.

## How much space it frees

Snapshots share chunks, so deleting one only frees the data no other snapshot uses. That can be much less than the snapshot's size. Your other snapshots stay complete.

The size Frost shows is an estimate from before compression. Your storage may take a while to show the space as free.

## Delete old snapshots automatically

Tell Frost how many days, weeks and months to keep a snapshot for:

```sh
frost config set keep.daily 7
frost config set keep.weekly 4
frost config set keep.monthly 12
```

After each backup, Frost then keeps the newest snapshot from each of the last 7 days, 4 weeks and 12 months, and deletes this computer's others. All three are `0` at first, which keeps everything.

- A snapshot stays if any of the three keeps it.
- Everything from the last 24 hours stays, and so does the newest snapshot.
- Only days, weeks and months with a snapshot count, so a computer that was off for a month doesn't lose its history. Weeks start on Monday.
- Snapshots of different folders are counted separately. A backup made while a drive was unplugged never replaces a complete one.
- Snapshots from other computers aren't touched. Set this on each computer.

To see which snapshots the next backup would delete:

```sh
frost backup --dry-run
```

A backup that fails, or whose spot check finds a new problem, deletes nothing.

## Several computers

Any computer that shares the storage can delete any snapshot. Frost says when one isn't from the computer you're using. A deletion can't run while another computer backs up, and a scheduled backup waits for a deletion to finish.

Update Frost on every computer before you delete the first snapshot, and let any running backup finish. Frost v0.1.0 can't open the storage afterwards. It says "repository format v3 isn't supported by this Frost" until it's updated.

## If a deletion stops

Run the same command again. The snapshot leaves the list first, so a half-deleted one never looks like it still works. If you don't come back to it, the next deletion finishes it.

If Frost says "the file list of snapshot ... is missing or damaged", it can't tell which data that snapshot needs, so it deletes nothing. A snapshot like that can't be restored any more. Delete it too, in the same command.
