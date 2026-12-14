# arch-auto-install — movido para `mahatmus-tech/dotfiles`

Este repositório foi **descontinuado em setembro de 2026**. Tudo o que ainda
era usado passou a viver como módulos em
[`mahatmus-tech/dotfiles/linux`](https://github.com/mahatmus-tech/dotfiles/tree/main/linux),
instaláveis com `linux/install.sh`. O código aqui fica só como histórico.

| fase daqui | destino no dotfiles |
|---|---|
| CachyOS repos + kernel (`arch-performance-settings.sh` 1-2) | descartado: o sistema já é CachyOS |
| scx scheduler (3) | `linux/system/scx` |
| sysctl + ntsync + watchdog blacklist (4) | `linux/system/kernel` (só chaves que Omarchy/CachyOS não definem) |
| NVIDIA modprobe/udev/persistenced (5) | `linux/system/nvidia` |
| sudoers `nvidia-smi -lgc` (5) | `linux/gaming/launchers` |
| I/O schedulers + SATA + fstrim (6) | `linux/system/storage` |
| zram + THP (7) | `linux/system/memory` |
| systemd `50-gaming-nice.conf` (8) | `linux/gaming/launchers` |
| áudio realtime (9) | `linux/system/audio` (só udev; realtime fica com o rtkit do Omarchy) |
| `game-boost` (10) | `linux/gaming/launchers` |
| `tv-monitor`, `main-monitor`, `toggle-hdmi` (`install-omarchy.sh`) | `linux/gaming/launchers`, `linux/desktop/hyprland` (versões Lua) |
| `toggle-hdmi-bitdepth` | descartado |
| Hyprland gaming config (`gaming.conf`) | já em `linux/desktop/hyprland/hypr/windows.lua` |
| Voxtype, Cliamp | `linux/apps/voxtype`, `linux/apps/cliamp` |
| Steam settings + pacotes de gaming (`install-arch.sh`, README) | `linux/gaming/steam/steam.org` |
| `install-arch.sh`, `install-hyprland.sh` (JaKooLit) | descartados: Omarchy substitui |

Índice completo e justificativas: `linux/system/system.org` no dotfiles.
