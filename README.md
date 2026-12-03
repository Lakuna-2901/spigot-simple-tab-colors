# SimpleTabColors
This tiny Plugin modifies the Tab-List to show colored Player-Names. To give a Player a certain color give him the specific Permission.

## Install
Grab a current Release from [here](https://github.com/menzerath/spigot-simple-tab-colors/releases) and copy it into your Plugins-Directory.  
Now you are able to give the Player/Group a Permission (`simpletabcolors.X`) which will result in a specific color.

### Example Configuration
```
groups:
  User:
    default: true
    build: false
    prefix: '&7[User] '
    permissions:
    - simpletabcolors.7
    - sg.arena.join.*
    - sg.lobby.join
    - sg.arena.vote
  Admin:
    default: false
    build: false
    prefix: '&c[Admin] '
    permissions:
    - simpletabcolors.c
    - -simpletabcolors.*
    - '*'
users:
  ...
```

---

## Revival port — Paper 1.21.1

This repository is an unofficial revival fork of [menzerath/spigot-simple-tab-colors](https://github.com/menzerath/spigot-simple-tab-colors). The original project is no longer maintained for current servers, so it has been ported to **Paper 1.21.1** (Java 21). All credit for the original plugin goes to its original author(s). The original license and copyright notices are preserved unchanged — see `LICENSE` in this repository (license: MIT).

Current port version: **1.0.1-lakuna.2** — see [CHANGELOG.md](CHANGELOG.md) for the port's change history.

What changed in the port:
- Spigot API 1.11.2 -> Paper API 1.21.1; Java 21. The original Java code is unchanged.
- 1.0.1-lakuna.2: all 22 permissions are now declared in plugin.yml with default: op, so behaviour is unchanged but permission plugins can see them.
