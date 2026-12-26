# fedora-hyprland

> **This project is finished and no longer maintained.** Its successor is
> **[Noctalia Starter for Fedora](https://github.com/Finoo125/noctalia-starter-fedora)**: the same idea for Fedora 45, with a
> full-screen installer, seven finished looks, and Umbriel, Hyprland or niri.
>
> **You use fedora-hyprland?** Upgrade to Fedora 45, then run the new project's
> [install command](https://github.com/Finoo125/noctalia-starter-fedora#install). It takes your setup over:
> [what it changes](https://github.com/Finoo125/noctalia-starter-fedora/blob/main/docs/everyday.md#moving-from-fedora-hyprland).
>
> **`update` stops with "Not possible to fast-forward"?** This project's history was replaced on 26 December 2026. This gets
> the last version (it discards changes you made to files in that folder):
> `git -C ~/.local/share/fedora-hyprland fetch && git -C ~/.local/share/fedora-hyprland reset --hard origin/main`

One command turns a fresh **Fedora 44 Minimal** install into a complete **Hyprland + Noctalia v5** desktop,
in the spirit of CachyOS's Hyprland/Noctalia edition, but on a stable Fedora base.

You get Hyprland with Noctalia (bar, launcher, notifications, lock screen, wallpapers), the Noctalia login screen,
Ayu colors everywhere, Papirus icons, Classic Pointer cursors (light and dark),
Ghostty and kitty (both in the desktop's colors), Luciole (Noctalia's file manager, also its file dialogs),
KDE apps in the desktop's colors (Dolphin with NAS shares,
Android/iPhone, cameras, NTFS/exFAT/Mac drives; Okular, Gwenview, Kate, Ark, KCalc, Partition Manager, Discover),
a minimal KDE Plasma session as a fallback, Firefox, codecs, gaming (Steam, Lutris, ProtonPlus, Heroic), dev tools (VS Code, JetBrains Toolbox, GitHub CLI, Docker,
Podman, Python 3.12–3.14, Node.js LTS), apps as RPMs where one exists (Flathub for the rest), fingerprint login,
printing with common printer drivers, VPN (OpenVPN, OpenConnect, WireGuard), automatic btrfs snapshots before every
update plus a monthly scrub, Pika Backup, and one `update` command for everything.

## Before you start

1. Download the Fedora 44 **Everything** netinstall ISO and choose **Minimal Install**.
   On a laptop without a network cable, also tick **Hardware Support** and **Common NetworkManager Submodules**,
   otherwise Wi-Fi doesn't work after the first boot.
2. Keep the default automatic partitioning (btrfs). Snapshots need it.
3. After the first boot, make sure you're online (`nmtui` for Wi-Fi).

## Install

```bash
sudo dnf install -y git
git clone https://github.com/Finoo125/fedora-hyprland ~/.local/share/fedora-hyprland
~/.local/share/fedora-hyprland/install.sh
systemctl reboot
```

Run it as your normal user; it asks for your password when it needs it. A full log is kept in
`~/.cache/fedora-hyprland/install.log`. If something fails, fix it and run `install.sh` again: finished steps are skipped.

First it shows the language, keyboard layout and timezone you picked in the Fedora installer. Press Enter to keep them,
or answer `n` to choose others. Hyprland and the login screen use the system keyboard layout. To change it later:
`sudo localectl set-x11-keymap us`, then `update`.

At the end it may ask four questions: enroll a fingerprint, take hourly snapshots of `/home`, add system snapshots to
the boot menu, and install the ArtCraft Launcher (alpha creative apps). A "no" is remembered, so you aren't asked again.

## Snapshots and backups

- **System:** snapper snapshots `/` before and after every package change (see *If something breaks*). The newest 30 or
  so stay; older ones are deleted automatically.
- **Boot menu (optional):** [grub-btrfs](https://github.com/Antynea/grub-btrfs) adds a **Fedora snapshots** submenu to
  GRUB, so you can start the system as it was before an update even when it no longer boots normally.
- **Your files (optional):** hourly snapshots of `/home`, 12 hourly and 7 daily kept. Restore a deleted or overwritten
  file from Btrfs Assistant → Snapper → home, or copy it out of `/home/.snapshots/<number>/snapshot/` without sudo.
- **Backups:** snapshots live on the same disk, so they don't survive a dead SSD or a lost laptop. Open **Pika Backup**,
  pick an external drive or a server, and turn on its schedule. Pika's backups are encrypted and deduplicated.

## Update

```bash
update
```

It upgrades system packages (snapper takes a snapshot before and after), rebuilds the NVIDIA module for a new kernel
if you have one, updates Flatpaks and firmware, pulls this repo and re-runs `install.sh` so new defaults arrive.

## Keybinds

The CachyOS `cachyos-hypr-noctalia` set. Super is the Windows key.

**Apps**

| Keys | Action |
|---|---|
| Super+Return | Ghostty (opens instantly: Ghostty keeps running in the background) |
| Super+E / W / T / C | Luciole / Firefox / Kate / KCalc |
| Calculator key | calculator |
| Ctrl+Shift+Escape | btop |

**Windows**

| Keys | Action |
|---|---|
| Super+Q, Super+Escape | close window, force-kill (click a window) |
| Super+F, Super+D, Super+Alt+Space | fullscreen, maximize, float |
| Super+J | swap with the main window |
| Super+arrows, Super+Shift+arrows | move focus, move window |
| Alt+Tab, Super+Tab | cycle windows, window switcher |
| Super+S | scratchpad |
| Super+mouse drag (left / right) | move / resize window |
| Super+Minus / Plus | zoom |

**Noctalia**

| Keys | Action |
|---|---|
| Super+Space, Super+. | launcher, emoji picker |
| Super+X, Super+Z, Super+A | control center, settings, notifications |
| Super+V, Super+P | clipboard history, color picker |
| Super+L, Super+Alt+C | lock, session menu |
| Super+Shift+W | wallpaper picker |
| Print / Super+Print | screenshot of a region / of the screen |
| Super+Shift+S | start / stop screen recording (asks what to record; saved to ~/Videos/Recordings) |

**Hardware keys and touchpad.** Volume, mic, media and brightness keys also work on the lock screen.

| Keys | Action |
|---|---|
| Volume up / down / mute, mic mute | volume and microphone (hold to repeat) |
| Play/Pause, Next, Previous | media control |
| Brightness up / down | screen brightness (hold to repeat) |
| Three-finger swipe sideways | switch workspace |

**Desks:** there are five linked desks. Each desk is a pair of workspaces, one per monitor.
Every session starts on desk 1, so the first apps you open land there.

| Keys | Action |
|---|---|
| Super+1..5 | switch both monitors to desk 1–5 |
| Ctrl+Super+Left / Right | previous / next desk (stops at desk 1 and 5) |
| Super+Shift+1..5 | send the window to desk 1–5 on its monitor (you stay where you are) |
| Ctrl+Super+Shift+Left / Right | take the window to the previous / next desk (you go with it) |
| Super+Alt+1 / 2 | focus the portrait / main monitor |

## Monitors and docking

The layout is set up for two HP monitors, matched by model name, so it works on any dock port and with both laptops:

- **HP E27q G5**: portrait, on the left
- **HP X27i**: on the right, at the highest refresh rate the dock allows

When an external monitor is connected, the laptop screen turns off. When the last one is unplugged, it turns back on
immediately. One wallpaper spans both monitors.

To use other monitors, run `hyprctl monitors` and put your own rules in `~/.config/hypr/hyprland.lua`, for example:

```lua
hl.monitor({ output = "desc:Dell Inc. DELL U2723QE", mode = "preferred", position = "0x0", scale = 1.5 })
```

If the portrait monitor shows the picture upside down, override its rotation with `transform = 1` instead of `3`.

## KDE apps and the Plasma fallback

The file manager is Luciole, Noctalia's own: folders open in it, file dialogs come from it, and it takes
Noctalia's colors directly. Dolphin stays for the Plasma session and for NAS shares and phones (KIO).

The other everyday apps are KDE's: Okular (PDFs), Gwenview (images), Kate (text), Ark (archives), KCalc,
KDE Partition Manager (disks) and Discover (apps). Noctalia writes its colors as a KDE color scheme, and
hyprqt6engine hands it to every Qt/KDE app in Hyprland together with Breeze, Papirus and the desktop's fonts.
GTK apps (Firefox, Steam, pavucontrol) get the same colors through adw-gtk3 and Noctalia's GTK templates.
Flatpak apps get them too: GTK ones through adw-gtk3's Flatpak theme, Qt ones through the KDE runtime's theme.
Firefox needs the [Pywalfox](https://addons.mozilla.org/firefox/addon/pywalfox/) add-on to follow the colors.
File dialogs are KDE's too, so they match.

**KDE Plasma** is installed as a minimal session (no extra apps, no second login manager) for when Hyprland breaks
after an update. Pick **Plasma** on the login screen instead of Hyprland. It uses the same color scheme, icons and
cursor, and the same keyring (gnome-keyring; KWallet is turned off), so saved passwords work in both. Leave Plasma's
Appearance settings alone: they change the same files that give Hyprland its look.

Installs from before this change are moved over once on the next `update`: the old GTK apps (Thunar, Papers, qView,
GNOME Text Editor, Calculator, Software, Disks, GParted, VLC, File Roller) are removed, and only the changed lines
of your `mimeapps.list`, `uwsm/env` and `hyprland-portals.conf` are rewritten. If dnf would also remove something
else, nothing is removed and the installer says what it found.

## Looks

`noctalia-preset` switches the whole look in one go: palette, bar, panels, desktop widgets and wallpaper. The colors
come from the wallpaper, so the apps (Ghostty, kitty, GTK, KDE, Luciole, Firefox) change with it.

```bash
noctalia-preset            # list the looks; * marks the active one
noctalia-preset waterfall  # use one
noctalia-preset off        # back to Ayu and the wallpaper you had before
```

| Look | Wallpaper | Style |
|---|---|---|
| `waterfall` | forest gorge with a turquoise lake | teal, capsule bar, see-through panels; time at the top, calendar and music on the right |
| `island`, `lagoon`, `seaside`, `coast` | island, tropical lagoon, village street to the sea, coastal town | the waterfall style with other blue wallpapers |
| `dusk` | golden field at sunset | warm, floating bar, soft panels |
| `night` | the same field at night | deep blue, no bar background (only the capsules), see-through panels |

A look is a Noctalia config file in `config/noctalia/presets` with a `# wallpaper = PATH` line; the active one is
linked as `~/.config/noctalia/30-preset.toml`, so it updates with `update`. Your own go in `~/.config/noctalia-presets`
and win over a repo look of the same name. The widget positions are made for a 1920x1080 screen; move them with
Settings → Desktop → Toggle Editor (they are then saved in Noctalia's settings).

## Power profiles

Noctalia's power toggle switches TuneD profiles. **Balanced** runs at full speed on AC and switches to plain
balanced on battery. Fedora's default is the more aggressive balanced-battery, which roughly doubles app start
times. Pick **Power saver** when you need the battery to last.

## Your own changes

| Yours (created once, never overwritten) | Regenerated on every install.sh run |
|---|---|
| `~/.config/hypr/hyprland.lua` (put overrides at the bottom) | `~/.config/environment.d/60-fedora-hyprland-gpu.conf` (NVIDIA only) |
| `~/.config/ghostty/config`, `~/.config/kitty/kitty.conf`, `~/.config/btop/btop.conf`, `~/.config/gtk-*/settings.ini`, `~/.config/hypr/hyprqt6engine.conf` | `~/.config/noctalia/10-fedora-hyprland-local.toml` |
| `~/.config/mimeapps.list`, `~/.config/uwsm/env`, `~/.config/xdg-desktop-portal/*-portals.conf` | `/etc/greetd/config.toml`, `/var/lib/noctalia-greeter/greeter.toml` |
| KDE look (`kdeglobals`, `kcminputrc`, `kwalletrc`), set once | |
| any other `~/.config/noctalia/*.toml` (`30-preset.toml` is the active look), `~/.config/noctalia-presets`, and everything you change in Noctalia's Settings | |

The defaults themselves live in this repo (`config/`) and arrive with `update`.

## NVIDIA (RTX 20 to RTX 50)

**Untested on real hardware so far.** If the installer finds an RTX 20–50 or GTX 16 card, it offers RPM Fusion's driver
(open kernel modules, CUDA, NVENC, Steam 32-bit libraries, suspend fixes). `NVIDIA=yes` or `NVIDIA=no` skips the question.
Older cards get a pointer to RPM Fusion's legacy driver.

- **Secure Boot:** you set a one-time password. After the reboot a blue **MOK management** screen appears:
  Enroll MOK → Continue → Yes → password → Reboot. That screen uses a **US keyboard layout**, so use only letters a–x
  and digits in the password.
- **Hybrid laptops:** the desktop runs on the integrated GPU. Start a game on the NVIDIA GPU with `nvidia-run <app>`,
  or the Steam launch option `nvidia-run %command%`.

## If something breaks

- **Bad update:** open Btrfs Assistant → Snapper, and restore the snapshot taken before the update.
- **Bad update and it won't boot:** in GRUB, open **Fedora snapshots** and pick the snapshot from before the update.
  `/boot` isn't part of the snapshots, so choose a kernel that was already installed back then (the older ones in the
  list). The snapshot starts read-only and some services may complain. That's expected. Open Btrfs Assistant, restore
  that snapshot and reboot. **Untested on real hardware so far.**
- **Hyprland itself is broken:** pick **Plasma** on the login screen, run `update` in Ghostty there, or restore
  a snapshot with Btrfs Assistant.
- **Won't boot to the desktop:** pick the previous kernel in the GRUB menu, or switch to a text console with
  Ctrl+Alt+F3, log in, and look at `~/.cache/fedora-hyprland/install.log`.

## Credits

- Keybind set from [CachyOS](https://github.com/CachyOS/cachyos-hypr-noctalia), written fresh for this repo.
- [Noctalia](https://github.com/noctalia-dev/noctalia), [Hyprland](https://hypr.land), the
  [lionheartp/Hyprland](https://copr.fedorainfracloud.org/coprs/lionheartp/Hyprland/) COPR and [Terra](https://terrapkg.com).
- Wallpapers belong to their authors and are downloaded from their repos during install, not stored here:
  [AngelJumbo/gruvbox-wallpapers](https://github.com/AngelJumbo/gruvbox-wallpapers),
  [D3Ext/aesthetic-wallpapers](https://github.com/D3Ext/aesthetic-wallpapers),
  [dharmx/walls](https://github.com/dharmx/walls),
  [vyrx-dev/Wallpapers](https://github.com/vyrx-dev/Wallpapers),
  [JaKooLit/Wallpaper-Bank](https://github.com/JaKooLit/Wallpaper-Bank).

## License

MIT for the code and configs in this repo. Wallpapers belong to their authors.
