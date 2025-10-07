# EdOS

Based on NixOS to tailor a ditro having the Software Engineers on mind.

## What is custom?

### Docker

Docker location can be adjusted to a desired location
```bash
 sudo rsync -aP /var/lib/docker /data/docker
 
 sudo nvim /etc/docker/daemon.json
 {
  "data-root": "/data/docker"
 }

```

- hyperland
- brave
- isenguard(neovim)
- uv (for python management)
- nvm (for javascript)
- cargo (for rust)
- go
- nerd fonts
- ghostty (terminal emulator)
- tmux (terminal manager)
- datagrip (database UI)
- tuxedo control center (if required)
