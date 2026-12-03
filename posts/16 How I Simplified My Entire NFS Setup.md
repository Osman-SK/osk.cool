---
title: How I Simplified My Entire NFS Setup
date: 2026-12-03
tags:
  - "#HomeLab"
  - "#nfs"
  - "#nfs-kernel-server"
  - k8s
  - Linux
  - macOS
  - Media
  - NAS
---
### Intro

I love NFS. I use it as the backbone for both my home media center and a personal cloud that all my devices can reach.

It solves two problems at once:
1. Personal cloud  
2. Home media server  
(and soon a third: home gaming / emulation storage)

I shared the basics earlier ([NFS setup](https://osk.cool/posts/04-network-file-share-setup.html) and [NFS personal cloud](https://www.linkedin.com/feed/update/urn:li:activity:7525908237649338368/)).  

As I added more shares and devices, though, `/etc/exports`, ownership, and permissions grew out of control.

I eventually realized I was making it harder than it needed to be.

### The game changer: `all_squash`

`all_squash` maps every client access to a single UID/GID on the server.  

That one change eliminated almost all of my ownership headaches and made permissions predictable again.

My environment is Ubuntu Server + macOS clients (plus Infuse on Apple TV and some Kubernetes volumes). With a few macOS-specific options, everything became smooth.

Here’s the philosophy I landed on:

### 1. One UID/GID to rule them all

```bash
sudo chown -R 1000:1000 /srv/
```

No more multi-user ownership conflicts.

### 2. Simple permissions

- Directories: `755` 
- Files: `644` 

Execute (`x`) is only needed on directories so clients can list and enter them. Regular files don’t need it.

```bash
sudo find /srv/ -type d -exec chmod 755 {} +
sudo find /srv/ -type f -exec chmod 644 {} +
```

Exception for Kubernetes:
```bash
sudo chmod -R 777 /srv/K8s/
```
Any pod UID can write without fighting permissions.

### 3. The options that actually matter

**On the server (`/etc/exports`)**  
- `insecure` — macOS (especially Finder) often uses high ports  
- `all_squash,anonuid=1000,anongid=1000` — the ownership fix  
- `sync` — safer for documents and saves  
- `no_subtree_check` — better performance, fewer edge cases  

**On the Mac** 
```bash
sudo mount -t nfs -o resvport,rw,noowners,locallocks server:/path /Volumes/mountpoint
```
- `resvport` — privileged port  
- `noowners` — files appear owned by your Mac user  
- `locallocks` — stops Finder/Infuse from crawling  

### Example exports

/etc/export
```text
# Documents — read/write from specific machines
/srv/Docs  192.168.XX.XX(rw,sync,no_subtree_check,insecure,all_squash,anonuid=1000,anongid=1000,fsid=3)

# Media — read-only for the whole LAN (Infuse / Apple TV)
/srv/Media  192.168.1.0/24(ro,sync,no_subtree_check,insecure,all_squash,anonuid=995,anongid=983,fsid=1)

# Kubernetes persistent volume
/srv/k8s-persistent  192.168.1.0/24(rw,sync,no_subtree_check,insecure,no_root_squash,no_all_squash,fsid=4)
```

For the read-only media share I created a dedicated system user (`readonly`) that is *not* in the main group, then squashed to it. Combined with `644`/`755`, clients only get “other” permissions.

### Apply changes

```bash
sudo exportfs -ra # apply
sudo exportfs -v # view
sudo systemctl restart nfs-kernel-server # apply-2
```

### Result

- Ownership problems basically disappeared  
- Permissions are consistent and easy to reason about  
- macOS, Infuse on Apple TV, and Kubernetes all play nicely  
- I can add new shares without the previous complexity

 The simplest model scales the best.