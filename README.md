# Breeze Plasma Dark

A KDE Breeze Plasma Dark skin for the **Y2Reborn** music player firmware.
It uses the Breeze Dark palette, Noto Sans text and Reborn's own white icons.

> **Warning: this skin is vibe coded.**
> Most of it was written with an AI coding tool and has had light manual review. It was checked with the Reborn preview tool and tested on a real player, but not every page has been tested on the device. Expect possible bugs or rough edges, and check the skin on your player before you rely on it.

## Features

- **Colours:** exact Breeze Dark greys: `#1B1E20` for the view, `#232629` for the window and panes, and `#31363B` for buttons and headers. Text and titles use `text`, subtitles and hints use `muted`, and `dim` is kept for inactive controls such as a switch that is off. Highlights, menus, dialogs, bars, switches and check boxes all use the KDE Breeze blue `#3DAEE9`. Selected rows use white text on that blue.
- **Fonts:** Noto Sans Regular and SemiBold at five sizes: small (13), body (15), label (16, semibold), title (19) and head (22) px. The top bar uses Reborn's built-in SemiBold faces (15 px for the title and clock, 13 px for the battery number) to match Reborn's stock bar.
- **Lines and corners:** 1 px `line` for separators inside lists and cards, `border` only for outlines around cards, cover art and panels. Corner radius is 4 for row art, the Home, Now Playing and scrub cover art, highlights, buttons and check boxes, 8 for switch tracks and sheets, and 10 for dialogs. The Artist page album covers and Cover Flow covers are square (`cover_shape`: `square`).
- **Top bar:** 32 px high, in Reborn's own style: back arrow at x 11, SemiBold title at x 44, and Reborn's stock status row at the right (clock, Wi-Fi, Bluetooth, USB, charge, battery number and battery). Home has a small vinyl icon (`vinyl`) where other pages have the back arrow.
- **Layout:** a small Places heading and list on the Home page with cover and playing info, and a full Now Playing page with artwork, quality line and output status. Music, folder, Radio, Audiobooks and Book lists look like Dolphin's Details view: a `Name` / `Details` header, 36 px rows, a 3 px grey scrollbar and a 16 px bottom position bar. The Now Playing and Home progress bars have a small white round knob. Now Playing has a three-row VU meter card (BASS, MID, HIGH) with segmented bars that show the audio level, in Breeze green, yellow and red, and the option icons sit in a row under the cover. Also a landscape volume bar with a horn icon, and styled menus, dialogs, sheets, toasts and keyboard. Page text, rows and icons line up at 16 px from the left edge (44 px after a back arrow). On Now Playing the output icon and label are `muted`, at x 12 and x 40, and line up with the `Playing` text on the right. Subtitles, times, counts and row details use `muted` grey.
- **Highlight rule:** the selected row in lists, pages, on the Home pane, in slide-up menus and in dialogs is an inset rounded KDE Breeze blue block (`#3DAEE9`) with white text, a 4 px inset and radius 4. In lists it stops before the scrollbar, or 4 px before the right edge when no scrollbar shows.
- **Focus:** check boxes and off switches keep their normal grey look when a row is focused and gain a thin white outline ring around them. An on switch on a focused row swaps colours: a white track with a blue knob, so it stands out from the blue highlight.
- **Icons:** Reborn's own icons, tinted by the skin so they take the right colour on every screen. The battery icon is drawn like Reborn's own: a rounded outline, a nub and a bar that shows the real battery level (red when low). The volume popup uses Reborn's speaker icon. A missing cover uses Reborn's own picture. Menus and dialogs use one soft shadow layer.

## Screenshots

All screenshots show the current skin.

| Home | Now Playing |
| --- | --- |
| ![Home](screenshots/01-home.png) | ![Now Playing](screenshots/02-now-playing.png) |

| Settings | Volume |
| --- | --- |
| ![Settings](screenshots/03-settings.png) | ![Volume](screenshots/04-volume.png) |

| Cover Flow | Songs |
| --- | --- |
| ![Cover Flow](screenshots/05-cover-flow.png) | ![Songs](screenshots/06-songs.png) |

| Scrub | Menu |
| --- | --- |
| ![Scrub](screenshots/07-scrub.png) | ![Menu](screenshots/08-menu.png) |

| Folders | Folder |
| --- | --- |
| ![Folders](screenshots/09-folders.png) | ![Folder](screenshots/10-folder.png) |

| Equalizer | Display |
| --- | --- |
| ![Equalizer](screenshots/11-equalizer.png) | ![Display](screenshots/12-display.png) |

## Screens covered

Home, Now Playing, Up Next / queue, library lists (artists, albums, songs, genres, folders), Radio, Audiobooks, Book, Album, Search, Cover Flow, track scrub, Settings and its parts (including Display and Battery Saver), Equalizer, menus, dialogs, toasts, volume overlay and the on-screen keyboard. The Artist page keeps Reborn's own simple layout.

## Install

The current version is **1.7**. It needs Reborn Beta 9.3.65 or later.

There are no release downloads. Get the skin from the repo:

1. Open the [repo page](https://github.com/remlap/y2-breeze-plasma-dark), click the green **Code** button, then **Download ZIP** and unpack it. Or run `git clone https://github.com/remlap/y2-breeze-plasma-dark.git`.
2. Copy the whole `BreezePlasmaDark` folder from inside the repo into the `Skins` folder on Internal Storage or on the SD card.
3. On the player, open **Settings → Skins** and pick **Breeze Plasma Dark**.

After you change any file inside the skin, copy the folder again and pick the skin again. Reborn reads the files when the skin is selected.

## Notes and limits

- **Smooth Scrolling:** turn **Settings → Customize → Smooth Scrolling** off. With it on, scrolled rows glide for about 190 ms behind the highlight, which looks like a bounce. This motion comes from Reborn itself, not from the skin, and it applies to both Reborn's own pages and the skin's lists.
- **Status row places are fixed.** The clock, Wi-Fi, Bluetooth, USB, charge, battery number and battery use the places from Reborn's stock bar code (`status_cluster`), at 24 px icon steps and 8 px between the battery number and the battery. The places are worked out for a 3-digit number (100). Stock moves the icons with the width of the number; a skin has fixed places, so at 72 the icons stay left of where stock puts them.
- **Screenshots use preview data.** They were rendered with the Reborn preview tool, not taken on a player. Cover art in them is placeholder art from the tool. The year on Now Playing and Cover Flow, the charging state on Settings and the 72 battery number come from preview fixture data.
- **`images/tick.png`** is an invisible two-frame picture used on Home so the remaining-time text redraws every second, because Reborn only redraws other screens on state changes.
- **Testing:** the skin was tested on a real player, but not every page. Please report if a screen looks wrong on your player.

## Files

```
BreezePlasmaDark/
  skin.json          the whole skin: palette, fonts, images, parts, screens
  images/tick.png    an invisible picture used so the time on Home redraws every second
  images/meter_off.png, images/meter_on.png  segmented VU meter blocks (from CoverGlow, CC-BY-4.0)
  fonts/             Noto Sans Regular and SemiBold, with the OFL licence
  README.txt         plain text readme for the skin store (no Markdown)
  LICENSE.txt        licence and credits
LICENSE.txt          licence and credits (copy of the skin licence)
```

## Changelog

Changes in each version, newest first.

### 1.7

- Now Playing: the cover and its frame are now 168 px at x 16, y 48. The option icons sit at y 228, centred between the cover and the scrub bar. The track details, heart and VU meter moved 4 px left, so the VU card ends at x 464, in line with the scrub bar. The scrub bar moved to y 268 and the time row to y 290, so the VU card, bar, time row and output row have even gaps.
- The track duration now shows on the focused row in album and song lists, the same as on normal rows.

### 1.6

- VU meter: the three rows now always draw their grey `#31363B` off blocks when nothing plays or playback is paused. Before, the bars were only drawn while playing, so the card sat empty when idle.
- The Now Playing option icons are packed left to right with no gaps, each in the next 24 px slot at y 224. Before, fixed slots could draw two icons on top of each other when shuffle, repeat or sleep were on.

### 1.5

- Now Playing redesigned around a VU meter. A rounded `window` card with a `border` outline sits in the right column (x 200 to 468, y 160 to 248) with three rows, `BASS`, `MID` and `HIGH`, and 190 px segmented bars that follow `level_bass`, `level_mid` and `level_high` while playing. The lit blocks change colour along the bar: Breeze green `#27AE60` for the first 18, yellow `#FDBD3F` for the next 3 and red `#DA4453` for the last 3, with `#31363B` off blocks. The three rows stay on screen as grey off blocks when nothing plays or playback is paused. The blocks use the meter texture pattern of the CoverGlow skin by Frostie6ix and Codex (CC-BY-4.0), cut to 24 blocks and recoloured; credit is in `LICENSE.txt`.
- Now Playing: the cover is 160 px at x 16, y 48. The right column starts at x 200, 24 px after the cover. The option icons (EQ, normalise, crossfade, gapless, shuffle, repeat and the sleep moon) now sit in a row under the cover at y 224, packed left to right with no gaps (each takes the next 24 px slot), and the sleep icon no longer shows the time text. The scrub bar, time row and output row moved down 6 px (y 262, 284 and 317) to leave 14 px between the VU card and the scrub bar.

### 1.4

- Top bar matches Reborn's own bar: the skin top bar copies Reborn's stock bar (title and back arrow in Reborn's places and fonts, clock, Wi-Fi, Bluetooth, USB, charge, battery number and battery at the right in Reborn's stock sizes and colours, on the `bg` colour with no line). On Reborn's own pages (Apps, Software Update, Storage Usage, the skin store), which a skin cannot draw itself, the bar uses the stock places.
- Top bar status row: the clock, Wi-Fi, Bluetooth, USB, charge, battery number and battery now use the places Reborn's stock bar code (`status_cluster`) gives them, at 24 px icon steps and 8 px between the battery number and the battery. The places are worked out for a 3-digit number (100). Stock moves the icons with the width of the number; a skin has fixed places, so at 72 the icons stay left of where stock puts them.
- Home top bar: a small 22 px vinyl icon (Reborn's own `vinyl` icon) takes the place of the back arrow, matching the icon of the `Home & Lists` row on Settings.
- Keyboard pages (Search, Radio Search, Wi-Fi Password, New Playlist): the clock was cut off by the box that hides the old page title. The status row is now its own `status` part, shared by `titlebar` and `topbar`, and drawn again above that box, so the clock, icons and battery show in full.
- Top bar title and back arrow: the title, clock and battery number use Reborn's built-in SemiBold faces (`S15` 15 px, `S13` 13 px). Cover Flow (`Albums · 1 of 8`), the keyboard sheet title and the scrub title use the same `S15` face and the same place as other page titles; the old taller SemiBold title and the lighter `window` box behind it are gone. Every page with a back arrow keeps it at x 11, and its title starts at x 44. Now Playing and the scrub screen show the back arrow and the `Now Playing` title. Home has no back arrow, so a small vinyl icon (`vinyl`, Reborn's own icon at 22 px) sits at the chevron spot and the Home title starts at x 44 like other pages. A house character (`⌂`, `🏠`) is not in the fonts a skin can draw, so it would show as a `?` box.
- Icons now come from Reborn itself (Beta 10.4 has all of them: back, chevron, check, play/pause, shuffle, repeat, gapless, EQ, normalise, speaker, sleep, output, heart, info, warning and more; the battery is drawn with a rounded outline and a level bar like Reborn's own), so they match the settings pages. The USB status icon uses Reborn's stock icon too. Every custom icon picture is removed.
- Every other icon the skin draws is 22 px: Now Playing (heart, sleep timer, equalizer, normalise, crossfade, gapless, shuffle, repeat, output), Play All and Shuffle All, notes, chevrons, checks, sheets, menus, volume and the compact volume, toasts and dialogs. On Now Playing the equalizer, normalise, crossfade and gapless icons sit on the same line as shuffle and repeat.
- Artist page album covers and Cover Flow covers are now square, set by `cover_shape` in `skin.json`. Reborn uses one cover shape for the whole skin, so both pages change together. Row art on the Home playing panel, Now Playing, scrub and the list rows keeps its 4 px rounded corners.
- Home and Settings share one split: both have the dark window-coloured left pane 0 to 259 px, the highlight stops at 249, the scrollbar sits at x 262, the divider line at x 267 in the `rule` colour, running from y 39 to 351 (the same top and bottom as the Settings line), the pane runs from y 35 to 359, and the right side (cover, progress bar and text on Home; details on Settings) uses x 277 to 468, except the Home progress bar, which starts at x 280. Settings pages get the pane colour from `screen_settings | screen_wifi | ...` rectangles at the top of `parts.row` and `parts.row_focused`: a 36 px band from the row top, an 8 px patch below it and a band from y 44 down.
- Settings pages: the arrow, check box and switch on the right stay in one place on the highlighted row. Before, they moved 10 px left when a row was selected.
- Settings pages: scrolling no longer hides the back arrow and title at the left of the top bar. Each row used to paint the dark left pane as one tall rectangle. With row motion on, the extra row above the visible list is drawn above the bar, so its rectangle painted over the bar. The pane is now split into a short band the row draws for itself and a lower band that starts at the list top, so nothing from the row above reaches the bar. The `topbar` copy on the `list` layout also redraws the bar after the list.
- Home progress bar: it starts at x 280 instead of x 277, so the white dot at the start of a track sits 7 px from the divider line instead of 4 px. The right edge stays at 468.
- Album pages show each song's length on the right, next to its track number.
- Checked with the Reborn Beta 10.4 preview: the new pages (For You, Podcasts, Videos, Skins and the skin store, Apps, Storage Usage) use the existing list and page layouts, and Reborn's own pages use the skin colours.

### 1.3

- Equalizer screen: the skin top bar, 36 px rows, rounded blue highlight and Breeze check boxes. The live EQ curve card stays.
- Display screen: the brightness control is a Breeze card with a slider, and the other rows use the same rows, check boxes and status line as the rest of the skin. Battery Saver uses the same rows.
- The Folders page and its folder lists have no icons in the rows, so every row is plain text like the other lists. The top bar title has no folder icon either.
- Album, Search, Radio, Radio stations, Genres / Countries, Audiobooks and Book lists now have the Dolphin `Name` / `Details` header and the bottom position bar.
- Menu and dialog cards have a soft shadow. There is no frame line around the screen, so pages sit flat against the edge like Dolphin.
- New Breeze-style missing-cover picture. (Removed in 1.4: Reborn's own missing-cover picture is used now.)
- The warning icon is now a white warning triangle with an exclamation mark, so it reads clearly in error toasts and danger dialogs.
- The USB status icon is now the Breeze symbolic computer monitor, because a small trident was hard to read on the player. It uses the same outline style as the other status icons. (Changed in 1.4: Reborn's own USB icon is used now.)
- The crossfade icon is now two lines that merge into one arrow, so it is clearly different from gapless (two arrows) and shuffle (crossing arrows).
- The Artist page is left as Reborn's own simple layout.
- One blue everywhere: highlights, menus, pages, dialogs, bars, switches and check boxes all use the KDE Breeze blue `#3DAEE9`, with white text on highlighted rows. No second blue.
- Breeze style pass: Breeze symbolic icons, muted secondary text, a calmer 32 px top bar with a semibold title, white focus rings around switches and check boxes, 4 px inset highlights with radius 4, 36 px rows, a thinner grey scrollbar, 4 px cover corners with a thin border, and one soft shadow layer on menus and dialogs.
- Now Playing's and Home's progress bars have a white round knob.
- The main menu top bar says Home, with a small Places heading above the list like Dolphin.
- List headers show only Name and Details, with no sort arrow, because the lists cannot be sorted.
- A focused row with a switch that is on (for example Wheel Click under Buttons & Wheel, or the Home Menu rows) keeps the blue highlight and shows a white switch track with a blue knob, instead of turning white or blending into the blue.
- Equalizer and Display screenshots added.

### 1.2

- Breeze Dark look: exact KDE colours, a `Places` Home pane, a plain header title with a back arrow in the top bar, and Dolphin-style `Name` / `Details` headers with a bottom position bar on music and folder lists.
- Compact 35 px list rows with regular text, Breeze check boxes, and white text on the selected menu row.
- Top bar clock and status icons are white, with the clock at the right edge after the status icons. Home's playing panel, Now Playing and Cover Flow text is all white.
- Folders screen rows show Breeze drive, SD card and folder icons; the battery icon comes from the Breeze SVG. (Changed in 1.4: Reborn's own icons are used now.)
- One set of colours, lines, corners, fonts and padding across the screens.
- The focus highlight on list menus is rounded. Check boxes sit clear of the highlight edge.
- Focused rows use dark text on the blue highlight so the text stays readable.
- In lists, the highlight stops 6 px before the scrollbar.
- The favourite heart is solid. The heart and the sleep timer show on Now Playing.
- Now Playing: the year sits under the album, the output icons sit at the 20 px left margin, the output row lines up with the time row, and the playback status lines up with the remaining time.
- The option icons sit without gaps. The Normalise icon, row detail and keyboard title are fixed.
- The battery icon size and icon spacing in the top bar match.
- The artist page uses Reborn's own layout.
- The toast is narrower. Volume and toast placement and the progress bar alignment are fixed.
- The scrub screen hides the duplicate title.
- The Display screen shows the brightness slider card.

### 1.1

- All icons are white, including list notes, check marks, chevrons and the output icons on Now Playing.
- Info and warning icons are white instead of blue or red.

### 1.0

- First release of the skin.

## Credits and licence

- **Breeze Dark colours** come from the KDE Breeze project: <https://invent.kde.org/plasma/breeze>.
- **Icons and pictures** all come from Reborn itself, except the VU meter blocks (`images/meter_off.png`, `images/meter_on.png`). These are adapted from the meter textures of the CoverGlow skin by Frostie6ix and Codex (CC-BY-4.0), cut to 24 blocks and recoloured (see `LICENSE.txt`). The skin ships no Breeze images.
- **Fonts:** Noto Sans, licensed under the SIL Open Font License 1.1; see `BreezePlasmaDark/fonts/OFL.txt`.
- The skin files themselves are released under CC0 1.0. See `LICENSE.txt` or `BreezePlasmaDark/LICENSE.txt`.

## Contributors

- **remlap** — creator and maintainer
  - **Buffy** (Freebuff coding agent) — AI contributor: layout, icons, skin code and preview screenshots
