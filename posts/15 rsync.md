---
title: rsync
date: 2026-10-27
tags:
  - "#Linux"
---
### Intro

Falling in love with 'rsync' binary on Linux lately ...  
  
This binary makes it easy to not only copy, but only copies what has changed. Game changer for large file copies!  
  
Makes a great synchronization utility for disks.  
  
On a side bonus; it works with remote locations (unlike cp, mv commands; like scp).  
  
Have been using happily for a while. The only downside so far is the anxiety of making a flag/option or any other mistake (for large and important files).  
  
--dry-run exists and helps a bit.  
  
Having taken extensive notes and copy-pastable exact commands also helps reduce error and anxiety ;)  

### CLI 

Try:  
  
```bash

rsync -av copyFromDirectory/ copyToDirectory/  

```
  
-a = archive (recursive, preserves permissions, ownership, timestamps, etc.)  
-v = verbose  
  
An important got ya:  
  
trailing slashes ('/') after directories are important;  
  
This one copies the contents of 'copyFromDirectory':  
rsync -av copyFromDirectory/ copyToDirectory/  
  
This one copies the directory itself:  
rsync -av copyFromDirectory copyToDirectory/  
  
Anyways, as with all commands, Linux does not hold your hand; be careful using them!

Here is another bonus that is similar to what I use for real backups:

```bash

sudo rsync --dry-run -aAXHvPh --delete /to-be-copied/ /to-be-pasted/ 
# for real sync: exclude --dry-run

# flags explained:
-a = archive (recursive, preserves permissions, ownership, timestamps, etc.)
-A = ACLs
-X = extended attributes
-H = hard links
-v = verbose
-h = human readable data and speed
-P = --partial and --progress
--delete = make the destination an exact mirror (removes files on dest that no longer exist on source)

```

It took some getting used to the workflow, works great now. Might be a good part of a cronjob/script automation.

