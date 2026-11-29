# Lab 3 — Wildcards, Hard Links and Symbolic Links: individual report

- Student name/ID: e20230191
- Ubuntu username: gic-nhel-sokunthika
- My values (`oslab values lab3`): name = bridge, tag = backup, v1 = 285, v2 = 319
- Files: `evidence/wildcards.txt`, `evidence/links.txt`, `evidence/replacement.txt`, `evidence/checkpoint.txt`

## What I Saw

| State | What `cat` printed for the hard link | What `cat` printed for the symbolic link | What `readlink` printed |
|---|---|---|---|
| Before the rename | version 285 | version 285 | bridge.txt |
| After the rename, before the repair | version 285 | No such file or directory | bridge.txt |
| After a new file took the old name | version 285 | version 319 | bridge.txt |
| After my repair | version 285 | version 285 | bridge-backup.txt |

My repair (the two commands I wrote):
rm -- "bridge-soft.txt"
ln -s "bridge-backup.txt" "bridge-soft.txt"

## Explanation

The symbolic link stores only a name (a path), not the file itself. After I renamed the report, the stored name `bridge.txt` belonged to no file, so the link was dangling. When a new file took the name `bridge.txt`, the link worked again but read the new file (version 319). The hard link points to the inode, not to a name, so it kept reading the original data (version 285) through every step.

## What My Tests Do Not Prove

`cat` only shows what the content is, not whether two names are the same file. Only `ls -li` shows that, by comparing inode numbers and the link count.

## AI Note (optional)

I mistyped `bridgesoft.txt` in the `rm` command, so the old link was not deleted and `ln` failed with "Already exists". I checked it with `cat` and `readlink`, and fixed the typo.
