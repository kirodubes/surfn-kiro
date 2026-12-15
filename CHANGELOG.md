# Changelog

## 2026.12.15 — Surfn Kiro icon for Plank Reloaded

### What Changed

- Plank Reloaded has its own icon: a white anchor on a flat deep blue disc, so it no longer looks the same as
  Plank's light blue one.

### Technical Details

- `apps/scalable/plank-reloaded.svg` was a link to `plank.svg`; the link is removed and replaced by the same file
  as plain Surfn's new icon (`plank.svg` and `net.launchpad.plank.svg` are unchanged).

### Files Modified

- `usr/share/icons/Surfn-Kiro/apps/scalable/plank-reloaded.svg`
- `CHANGELOG.md`

## 2026.12.11 — A Kiro icon for archlinux-logout

### What Changed

- archlinux-logout has its own icon: a white power ring with a "k" as the power line, on a disc going from Kiro
  sky blue to emerald. Surfn Kiro had no icon for it, so the app's own red power button showed. The Calamares
  install slideshow uses the same icon.
- Alacritty-, Fish- and Fastfetch-tweak-tool have their own icons: a white `>_` prompt with each tool's mark
  (sliders, a fish, info bars) on a flat disc, orange, blue and purple. The Calamares slideshow uses the same icons.
- The four KiroTux premium apps share one brand icon: a white cut gem on a flat disc, cyan (Hyprland), rose (Niri),
  fire red (Wayfire) and teal (the X11 Kiro TWM Tweak Tool Premium). The KiroTux Premium slide in Calamares uses them.

### Technical Details

- Built on Surfn's disc and shadow layers (taken from `timeshift.svg`), with the gradient stops changed to
  `#34d399` / `#0ea5e9` and a white stroked glyph (3.2 wide) plus Surfn's 10 % offset shadow. Checked at 64 and
  22 px next to Surfn Kiro siblings.
- Same disc and shadow layers as the logout icon, but a flat fill (`#f28c28`, `#2f8fdc`, `#8e5cd9`) and no
  gradient: gradients are neo-candy's look (Erik). They show once the apps ask for these names (`Icon=`).
- Premium gems: same disc and shadow, flat `#1ea7d6`, `#d6407a`, `#e2553a`, `#16a38a`; gem outline 2.8 wide with
  2.0 facet lines and an 18 % white body. The four apps now ask for their own names and ship the same file in hicolor.

### Files Modified

- `usr/share/icons/Surfn-Kiro/apps/scalable/archlinux-logout.svg` (new)
- `usr/share/icons/Surfn-Kiro/apps/scalable/alacritty-tweak-tool.svg`, `fish-tweak-tool.svg`,
  `fastfetch-tweak-tool.svg` (new)
- `usr/share/icons/Surfn-Kiro/apps/scalable/kirotux-hyprland-premium.svg`, `kirotux-niri-premium.svg`,
  `kirotux-wayfire-premium.svg`, `kiro-twm-tweak-tool-premium.svg` (new)

## 2026.11.07 — The leave screen in white

### What Changed

- The Plasma leave screen showed Log Out as Surfn's green disc (and Shut Down as its red one) next to a white Cancel.
  Every button there (Log Out, Restart, Shut Down, Sleep, Hibernate) is now Breeze's monochrome line icon, white on
  dark and dark on light, like Cancel.
- The user picture on the leave screen (when no face is set) was Surfn's orange avatar; it is now a line person in
  Breeze's shape, in the same white and with the same thin line as the buttons beneath it.
- Variety's tray icon was the colourful Variety app icon on Plasma; it is now a monochrome line icon (Surfn-Plasma's
  art), white on dark and dark on light.
- XFCE (later the same day, Erik's call):
  - Menus and toolbars show Surfn's own colourful action icons again: Create URL Link, Paste, Create Document,
    Delete, Arrange Desktop Icons and the rest. Plasma keeps Breeze's line icons.
  - The tray and the session icons (Log Out, Restart, Shut Down, Suspend, Switch User) are white. They had been
    mid-grey, and Log Out was Surfn's green disc.
  - Variety's tray icon is white like the rest of the XFCE tray.
- Journald Browser, Resources and tuned-gui showed Breeze's or the app's own icon. They now use Surfn's log
  viewer, system monitor and CPU-chip icons, the same mapping neo-candy-icons uses.
- Resources, btop++, System Monitor and Task Manager had the same monitor icon. The graph line now has its own
  colour per app: cyan, orange, magenta, and green for Task Manager.
- Thunar's toolbar icons match in size and line weight. Up and Home were solid shapes and looked bigger than the
  thin Back/Forward arrows, and Search was Numix's thick ring. Up is now Surfn's arrow, Home a thin line house,
  and Search Surfn's thin magnifier.
- A broken icon link is gone: `status/64@2x` pointed to an empty `status/64` folder that the package never
  shipped (git keeps no empty folders).
- Surfn Kiro starts to stand on its own (wave 1 of 3, apps): 1,027 app names it used to borrow from Numix
  Circle now live in the theme itself. They show Surfn's own flat icon instead of a round Numix Circle one
  (Ptyxis, PhotoQt, AppFlowy, Ghostty's `com.mitchellh.ghostty`, ...). Numix stays a fallback until the
  actions, file types and status icons follow.
- Wave 2 of 3: the 381 icon names that went blank on a test install without Numix now live in Surfn Kiro too,
  in XFCE and Plasma alike: tray states (Syncthing, MEGA, update levels, muted sound), file emblems, menu
  sub-categories (`applications-ide`, `-puzzles`, ...), devices (`laptop`), toolbar actions for apps like
  Inkscape and digiKam, rare file types, a few folders and emotes. They are Numix's own drawings, so nothing
  changes on screen: they look as they did with Numix installed.
- Wave 3 of 3: Surfn Kiro stands on its own. It no longer falls back to Numix, Numix Circle, Paper, Papirus or
  Moka, so the Numix packages can leave the ISO (kiro-iso and kiro-iso-next, same day).

### Technical Details

- The greeter asks for `iconSizes.huge` (64 px). Two things gave it Surfn's colour art:
  - `actions/32` and `actions/scalable` of `system-log-out` / `system-shutdown`: step 9 only swapped names Surfn drew
    in colour at small sizes. `system-log-out`, `system-reboot`, `system-shutdown`, `system-suspend` and
    `system-suspend-hibernate` are now in `_src/breeze-actions` (Breeze files + `NAMES.txt`): Breeze's 16-32 px.
  - Surfn's app icons of the same names (`apps/scalable`, Size 48) beat Breeze's `actions/32` at 64 px. New step 10
    (`_src/accent/make_leave_screen.py`) moves them to `<name>-surfn.svg`; the icons linking to them keep their art
    (`reboot`, `view-refresh`, `xfpm-suspend`, ...).
- Aliases keep Surfn's art where Breeze has no file of that size (`application-exit`, `gtk-quit`, ... at 16 px and
  scalable) through `system-shutdown-surfn.svg`; `system-logout.svg` (Surfn's own name) stays as it was.
- The avatar is `user-identity` at 64 px, found in `apps/scalable` (a link to Surfn's `user.svg`). Step 10 now
  writes `_src/leave/user-identity.svg` there; the other names linking to `user.svg` keep Surfn's orange. Breeze's
  24 px person scaled to ~66 px drew 2.7 px lines next to the ~1 px of the 32 px buttons, so it is redrawn as
  strokes (circle + arc on Breeze's 24 px grid, `stroke-width` 0.5).
- `xfsm-logout` (XFCE's Log Out entry) now links to Breeze's `system-log-out` at 16-32 px, which has the white
  fallback. A morning build had linked it to Surfn's green `system-logout`; Erik wants it white. No scalable copy:
  GTK uses the 32 px one.
- GTK ignores the Plasma hook and draws the `ColorScheme-Text` fallback. `make_breeze_icons.py` now writes
  `#ffffff` instead of `#8c939d` for everything from step 8 (`white=True`: panel/tray) and for every
  session/power name (`SESSION` pattern) in any step. Menu and toolbar icons keep `#8c939d`.
  `_src/tray/variety-indicator.svg` fallback → `#ffffff`.
- New step 13: `actions-gtk/{16,22,24,32}` (+ `@2x`), 2,262 files of Surfn's own art for the step-9 names. Session
  names are left out. The folders are listed last with `Context=Panel`:
  - GTK takes the last of two equal-size folders, so XFCE gets Surfn's colour.
  - KDE ignores folders whose context it doesn't know, so Plasma keeps Breeze.
  - Checked on the VM with GTK lookups, `kiconfinder6` and XFCE's desktop menu.
- New step 14: relative links in `apps/scalable`:
  - `org.kde.kjournaldbrowser` → `utilities-log-viewer`
  - `org.gnome.Resources` → `utilities-system-monitor`
  - `tuned` → `indicator-cpufreq`

  Checked with `kiconfinder6` on the VM.
- New step 15: Surfn's monitor draws its line in `fill:#00ff00`, and all four apps linked to
  `utilities-system-monitor`. Now:
  - `btop` → `#ff9f1c` (real file)
  - `org.gnome.Resources` → `#00c6ff` (real file)
  - `utilities-system-monitor` → `#ff4fd8`; Plasma's System Monitor, ksysguard and the other monitor aliases follow it.
  - `org.xfce.taskmanager` / `xfce4-taskmanager` → the kept original, `utilities-system-monitor-green.svg`.
- New step 16 (`actions/symbolic`, Erik's pick: row 4 of four):
  - `go-up-symbolic` = Surfn's `go-previous-symbolic` turned 90°.
  - `go-home-symbolic` = Breeze's 16 px `go-home` (`_src/toolbar`, LGPL; `LICENSE-breeze` now 3,320 files, and its header notes the white fallback).
  - `system-search-symbolic` (new) → link to `edit-find-symbolic`. Before, Surfn had none, so the lookup fell to Numix.
  - None of the three had aliases, so only these names change.
- New step 12: the build writes `Name=Surfn Kiro` / `Comment=` itself. Before, a rebuild reset `index.theme` to
  Surfn's name. `changed.tsv` moves from `usr/share/icons/` (it would ship) to `_src/`.
- New step 17: empty size folders are removed with their `@2x` link and their `index.theme` entries (only
  `status/64` today). Found on a test install of the v26.11.07 ISO.
- New step 18 reads Numix Circle's `48/apps` (installed on the build box). For each name Surfn Kiro has no file
  for: 1,026 are Numix Circle aliases, written as relative links in `apps/scalable` to Surfn's own art of the
  same target; the one real file (`drakconf.svg`) is copied and credited in `LICENSE-third-party`. Checked
  with GTK and `kiconfinder6`: the names resolve inside Surfn-Kiro, and the hq menu icons are unchanged
  apart from Ghostty (its own icon before, Surfn's `ghostty.svg` now).
- New step 19 reads the name list `_src/numix-wave2.txt` (measured on the VM: names GTK found nowhere once
  both Numix packages were removed; folder colour copies left out). Each Numix size lands in Surfn's folder of
  the same type and size, or in the type's `scalable` folder (`symbolic` for emotes) when Surfn has no such
  size; the largest drawing goes there. Links are copied as files, so the Numix look is kept even where Surfn
  has its own art for the link target. 1,105 files, no new folders. KDE looks for the exact name in every
  inherited theme before shortening it, so Plasma used these Numix icons too (374 of 381, checked with
  `kiconfinder6`).
- `index.theme`: `Inherits=breeze,gnome,hicolor` (was `Numix,Numix-Circle,breeze,Paper,Papirus,Moka,gnome,hicolor`),
  written by step 12 so a rebuild keeps it. Breeze stays: Plasma needs it, and Surfn Kiro is partly built from it.
- `LICENSE-breeze`: 34 files added (3,319).
- Variety asks `variety-indicator` (`-dark` with the Dark option). Surfn keeps those in `panel/`, and KDE skips
  folders with `Context=Panel`: KIconLoader then drops the last part of the name and shows `variety`. New step 11
  writes `_src/tray/variety-indicator.svg` (`ColorScheme-Text`, fallback `#8c939d`) as both names in
  `status/symbolic`. GTK still sees the `panel/` copies too. The first version carried the path's `d` twice
  (invalid XML: Qt drew it, GTK's loader refused it, an empty spot in the XFCE tray); fixed, checked with `xmllint`
  and a GTK load of every new icon.
- Credits for the sets Surfn was first built from: `LICENSE-third-party` lists 163 more files (2,592) from Ultra
  Flat (158), Flattr (3) and Super Flat Remix (1), all CC BY-NC-SA 4.0, and one Flat Remix icon (GPL-3.0); the
  README credits them too. Same byte-identical comparison as Surfn's; an Ultra Flat + Flattr match is listed under
  Flattr, an Ultra Flat + Super Flat Remix match under Ultra Flat.

### Files Modified

- `usr/share/icons/Surfn-Kiro/actions/*/system-{log-out,reboot,shutdown,suspend,suspend-hibernate}.svg`
- `usr/share/icons/Surfn-Kiro/{actions,apps}/*/system-*-surfn.svg` (new) and the aliases linking to them
- `usr/share/icons/Surfn-Kiro/status/symbolic/variety-indicator{,-dark}.svg` (new)
- `usr/share/icons/Surfn-Kiro/apps/scalable/user-identity.svg` (link to `user.svg` -> own line drawing)
- `usr/share/icons/Surfn-Kiro/actions/{16,22,24,32}/xfsm-logout.svg` (link to `system-log-out.svg`)
- `usr/share/icons/Surfn-Kiro/actions-gtk/*` (new, 2,262 files), `index.theme` (8 folders)
- `usr/share/icons/Surfn-Kiro/apps/scalable/{org.kde.kjournaldbrowser,tuned}.svg` (new links)
- `usr/share/icons/Surfn-Kiro/apps/scalable/{btop,org.gnome.Resources,utilities-system-monitor}.svg` (own colours),
  `utilities-system-monitor-green.svg` (new), `{org.xfce.taskmanager,xfce4-taskmanager}.svg` (links to it)
- `usr/share/icons/Surfn-Kiro/actions/symbolic/{go-up,go-home}-symbolic.svg`, `system-search-symbolic.svg` (new link)
- `usr/share/icons/Surfn-Kiro/index.theme` (`Inherits=`), `README.md` (Numix credit)
- `usr/share/icons/Surfn-Kiro/{actions,mimetypes,status,places,categories,emblems,devices,emotes}/*` (1,105 new)
- `usr/share/icons/Surfn-Kiro/apps/scalable/*` (1,027 new: 1,026 links + `drakconf.svg`), `LICENSE-third-party`
- `usr/share/icons/Surfn-Kiro/status/64@2x` (removed), `index.theme` (`status/64` entries), `_src/build_round2.py`
- `LICENSE-breeze`
- `usr/share/icons/Surfn-Kiro/**` panel/tray/session icons: fallback colour `#8c939d` → `#ffffff` (~760 files)
- `LICENSE-breeze`
- `LICENSE-third-party`, `README.md`
- `CHANGELOG.md`

## 2026.11.06 — Surfn Kiro: Surfn tuned for Plasma light and dark

### What Changed

- New icon theme branched from Surfn (tag 26.11.06). Surfn itself stays as it is; the Plasma work goes here.
- A full crawl of System Settings (100 modules, two levels deep), Kickoff, the tray and Dolphin in a Plasma VM,
  in light and dark, found icons that vanish on one of the two. This first release fixes the main ones:
  - Monochrome glyphs (panel, tray, symbolic and small action icons) now follow Plasma's text colour.
  - The Defaults button's white page has a grey outline (about 60 settings pages).
  - Dolphin's Places icons are mid grey instead of dark grey, readable on dark.
  - `edit-none` exists, so empty pages (Bluetooth, Splash Screen "None", ...) no longer show a pencil.
  - The System Sounds play button, the tray disc and show-desktop icons and the panel launcher show on light.
  - Two **Plasma global themes**, **Surfn Kiro Dark** and **Surfn Kiro Light**: Breeze Dark / Breeze Light with
    the Surfn Kiro icons, the light / dark Breeze cursor, the accent colour from the wallpaper and Plasma's stock
    wallpaper.
  - **Folders follow Plasma's accent colour.** With the accent taken from the wallpaper they match every
    wallpaper; GTK desktops keep Surfn's blue.
  - **The Places sidebar uses Breeze's monochrome line icons** (Home, Desktop, Documents, Downloads, Trash,
    Network, Recent, ...): dark on light, white on dark. The folders in the file view stay Surfn's, in colour.
  - **The panel and system tray use Breeze's monochrome icons too**: a thin up arrow instead of the heavy triangle,
    a line disc for devices, a line desktop for Show Desktop, and Breeze's volume, battery, network, Bluetooth,
    brightness, KDE Connect and Vaults icons.
  - **Buttons, toolbars and menus are monochrome**: the 283 action icons Surfn drew in colour (green Add, coloured
    Install from File and Download, red Remove and Delete, ...) use Breeze's line icons at 16 to 32 px.
    Delete keeps Breeze's red, as Breeze marks destructive actions.
  - The README's licence notes name every source that keeps its own licence: Breeze, Numix and Numix Circle,
    Papirus and Paper. New `LICENSE-third-party` lists 2,411 files by source.
  - **Public** shows its share glyph in Dolphin, and **Projects** has a new `</>` folder (GTK file managers).
  - Dolphin's **Recent Locations** has its own icon, a folder with a clock, instead of a plain blue folder.

### Technical Details

- Plasma recolours an SVG only with `fill="currentColor"` + `class="ColorScheme-Text"` and a
  `current-color-scheme` style block. Neutral greys in symbolic, panel and monochrome status/action icons were
  switched to that hook. The style block's fallback colour is what GTK desktops draw: the original colour for
  panel icons, mid grey `#8c939d` for small action icons.
- Icons with light and dark greys together (white letters on a grey badge) are left as drawn: one colour would
  erase the detail (718 skipped).
- QtSvg drops any group with a `filter:url(#...)`: Paper's no-op feBlend filter was stripped from 229 icons.
- KDE tries every `.png` size before any `.svg`, so the Places PNGs stay PNG: dark-grey 16/22/24 glyphs are
  lifted to mid grey with their alpha normalised, keeping Surfn's art.
- Page borders: a grey copy of the white page drawn underneath (QtSvg ignores `clipPath`, which drew a black page).
- Full theme, not an overlay: KDE trims a missing name inside the theme (`edit-none` → `edit`) before it asks an
  inherited theme.
- `folder-open-recent` did not exist in Surfn. At 16/22/24 px a new glyph is drawn in the Places style (folder +
  clock); `folder-recent` cannot be reused there because at those sizes it is the bare clock of Recent Files.
  32 px and up link to `folder-recent`, which already is a folder with a clock. Checked in Dolphin, light and dark.
- Global themes in `usr/share/plasma/look-and-feel/Surfn-Kiro-{Dark,Light}`: only `metadata.json`, a `defaults`
  file and previews. Everything they do not define (panel layout, lock screen, splash) comes from Breeze, so they
  follow Plasma updates. `[Wallpaper] Image=Next` is Plasma's own default wallpaper package, replaced each release.
  Previews taken in a Plasma VM over the stock wallpaper (Hanabi), with the accent folders.
- Accent folders: every raster folder (13 names, 9 sizes) became an SVG per size, pixel-exact. The folder body is one
  vector path with `class="ColorScheme-Accent"` (style fallback `#6ba4e7`, Surfn's blue, what GTK draws); glyph,
  paper and outline sit on top as an embedded PNG, the darker blues turned into black at the matching strength so
  they darken any accent. KDE takes any `.png` size before any `.svg`, so a converted name is SVG at every size: the
  small Places glyphs are wrapped unchanged, otherwise Dolphin scaled the 16 px glyph up instead of the folder.
- With places/ in SVG, a same-name SVG in another scalable dir ties and can win. `document-open`,
  `document-open-recent`, `folder-new`, `system-file-manager` and `org.gnome.Nautilus` stay real PNGs in places/ so
  they look as before; the app alias `apps/scalable/folder-templates.svg` is removed (it hid the Templates folder).
- `folder-public` added (the name KIO asks for, Surfn only had GTK's `folder-publicshare`); `folder-projects` drawn
  new. KIO has no icon name for XDG Projects, so Dolphin still shows a plain folder there.
- Places sidebar: Breeze's 16/22/24 px icons for 17 Places names (breeze-icons 6.31.0, LGPL-3.0-or-later, listed
  in `LICENSE-breeze`), GTK fallback colour `#8c939d`. Their bigger sizes became SVG wraps of Surfn's art (the
  PNG-first rule). Same-name SVGs in other contexts (`document-open-recent` in actions/apps, `network-workgroup`
  in apps/devices) moved to private names (`...-surfn-<context>.svg`) so they no longer beat the Places icon;
  the icons that linked to them keep their art.
- Panel and tray: step 8 swaps 270 `-symbolic` names (the tray asks `-symbolic` first; found by tracing
  plasmashell's icon lookups) for Breeze's: arrows, audio, microphone, battery, network (incl. Bluetooth and Wi-Fi
  levels), notifications, brightness, night light, optical media, drives, keyboard indicators, KDE Connect, Vaults,
  updates, camera, printer, clipboard, display. Breeze files kept in `_src/breeze-panel`; Surfn's own copies of
  those names are removed, or kept under `<name>-surfn.svg` where other icons link to them (6 Bluetooth files).
  `LICENSE-breeze` lists all 1,407 Breeze files.
- Buttons/toolbars: step 9 swaps the 283 colourful action names that Breeze has in monochrome (only the actions
  context, so app icons of the same name stay Surfn's; names in `_src/breeze-actions/NAMES.txt`). Aliases follow
  to Breeze in their own folder (`add` -> `list-add`, also Surfn's 24 -> 24@2x links); links from other contexts
  and Breeze-less large sizes keep Surfn's art as `<name>-surfn.svg` (98 files). 375 colourful action names have
  no Breeze counterpart and stay colourful. `LICENSE-breeze` now lists 3,285 files.
- `LICENSE-third-party`: every real file compared with the installed icon themes (byte-identical copies) plus
  Paper's author's export path in the SVGs (`_src/third_party.py`). Recoloured icons no longer match: a minimum.
- The build is deterministic now: when two colours tie for an icon's GTK fallback, the first one in the file wins
  (it was Python's set order, so two `status` icons changed grey once more).
- Known gap: applying the global theme sets the icons for KDE apps, but GTK apps keep the previous icon theme
  until the icons are picked once under Icons (or `plasma-changeicons Surfn-Kiro`). Breeze's own themes do sync.
- Build scripts are kept locally in `_src/` (not published): the build reruns from a Surfn tree.

### Files Modified

- `usr/share/icons/Surfn-Kiro/` (new theme, based on Surfn 26.11.06)
- `usr/share/plasma/look-and-feel/Surfn-Kiro-Dark/`, `Surfn-Kiro-Light/` (new)
- `LICENSE-breeze` (new)
- `README.md`, `CHANGELOG.md`, `LICENSE`, `setup.sh`, `up.sh`, `kiro.jpg`, `.gitignore`
