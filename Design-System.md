# Design System: tokens and presets

How the hub's screen gets its look
([#39](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/39)):
one file of **design tokens**, a small set of **presets** people can pick,
and the **time zone** "auto" mode needs. Written for anyone changing the UI
and for the Flutter app
([#48](https://github.com/CiprianTiro/stm32mp1-universal-controller/issues/48)),
which must look like the hub. Companion to [[UI-Layer]] (how the UI draws)
and [[Device-Model]] (the protocol).

| Dark · Sky | Light · Sky | Dark · Amber · compact | Light · Emerald · compact |
|---|---|---|---|
| ![](images/design-39/480x800-devices-dark-sky-comfortable.png) | ![](images/design-39/480x800-devices-light-sky-comfortable.png) | ![](images/design-39/480x800-devices-dark-amber-compact.png) | ![](images/design-39/480x800-devices-light-emerald-compact.png) |

## 🎨 One source: `tokens.json`

`linux_a7/ui_layer/ui/tokens.json` holds every color, text size, corner
radius and spacing the UI uses. **No component may contain a color of its
own**, and no text size, radius or spacing either: they all read the Slint
global `Theme` (`ui/theme.slint`).

| Read by | How |
|---|---|
| The hub's UI | `src/theme.rs` compiles the file in (`include_str!`) and writes the chosen preset into `Theme` at run time |
| The UI's build | `build.rs` passes the text sizes to Slint's compiler (see "Gotcha" below) |
| The boot image | `tools/welcome/make_welcome.py` reads `"splash"` |
| The Flutter app (#48) | reads the same file (it's in the repo; copy or reference it) |
| The PC preview | `tools/ui_preview` includes `theme.rs`, renders any preset |

What's in it:

| Group | Tokens | Notes |
|---|---|---|
| `modes.dark` / `modes.light` | `background`, `surface`, `surface-pressed`, `outline`, `text`, `text-muted`, `knob`, `error`, `ok` | one palette per mode |
| `accents` (ordered list) | `id`, `name`, `dark`, `light`, `on-accent-dark`, `on-accent-light` | Sky, Emerald, Amber, Violet, Rose. Each has a lighter shade for the dark background and a darker one for the light background, so it keeps its contrast; `on-accent` is the text color on an accent-filled button |
| `typography` | `caption` 14, `body` 16, `subtitle` 18, `heading` 20, `title` 24, `display` 48 | logical px |
| `radii` | `small` 4, `medium` 8 | circles and pills use half their own height |
| `density.comfortable` / `density.compact` | `touch-height` 48 / 40, `space-xxs` … `space-xl` 4–14 / 2–10 | rows and keys derive from `touch-height` |
| `layout` | `content-max-width` 760 | list/form pages on a monitor (#38) |
| `splash` | the boot image's five colors | **fixed**, whatever the preset: the welcome screen must match the boot image pixel for pixel (Slint global `Splash`) |
| `auto` | `light-from-hour` 7, `dark-from-hour` 19 | hub-local time |

The values in `theme.slint` are only the starting point (dark · sky ·
comfortable, `tokens.json`'s defaults): what shows before the hub has said
which preset is chosen. Keep them equal.

## 🧩 Presets

A preset is three choices, on **Settings → Appearance** (or from any paired
client):

| Choice | Values |
|---|---|
| Mode | `light`, `dark`, `auto` (light 07:00–19:00 in the hub's time zone) |
| Accent | `sky`, `emerald`, `amber`, `violet`, `rose` |
| Density | `comfortable` (finger-sized, the touchscreen), `compact` (more on screen) |

| Appearance page | … in dark · rose | Time zone | Settings |
|---|---|---|---|
| ![](images/design-39/480x800-appearance-light-violet-comfortable.png) | ![](images/design-39/480x800-appearance-dark-rose-comfortable.png) | ![](images/design-39/480x800-timezone-dark-sky-comfortable.png) | ![](images/design-39/480x800-settings-light-sky-comfortable.png) |

**Applied immediately, no restart:** `theme.rs` sets `Theme`'s properties,
and every element bound to them redraws. std-widgets' own palette (the
ListView scrollbar) follows `Theme.dark`. "Auto" is re-checked every 30 s.

On a monitor the same presets apply:

| 1280x720 · light · emerald · compact | 1280x720 · light · violet |
|---|---|
| ![](images/design-39/1280x720-devices-light-emerald-compact.png) | ![](images/design-39/1280x720-network-light-violet-comfortable.png) |

## 🕐 The hub's time zone

"Auto" needs local time, and the hub had none: its clock runs on **UTC**
(logs, certificates, AWS). So the time zone is a **hub setting**, not a
system change:

- picked on **Settings → Time zone**: a region, then a place (a list of
  ~400 zones would be unusable on a 4" screen);
- checked by the backend against the IANA database (`chrono-tz`, compiled
  in: the board has no `/usr/share/zoneinfo`);
- used by the UI for "auto" and the clock on the Settings page, and by #47's
  automations (time schedules, sunrise/sunset) later.

## 💾 Saved on the hub, shared with every client

`backend_daemon/src/settings.rs` keeps `{mode, accent, density,
time_zone}` in `settings.json` (next to the device registry, with checksum
and previous copy, see `store.rs`). A change from **any** client (the
touchscreen, a phone) is saved and pushed to every subscribed client as
`settings_changed`, so the screen follows a phone at once. Allowed for
every paired client: it only changes how things look.

```bash
python3 tools/hub_ws.py stm32mp1.local settings
python3 tools/hub_ws.py stm32mp1.local set-settings mode=light accent=violet density=compact
python3 tools/hub_ws.py stm32mp1.local set-settings time_zone=Europe/Bucharest
```

Protocol details: [[Device-Model]]. Checks: `mode` and `density` from their
lists; `accent` only by shape (1–24 lowercase letters; the list belongs to
the UI, an unknown id shows the default accent); `time_zone` against the
database. One bad field → nothing changes. A saved file with a value that
no longer passes (a zone removed from the database) loads with that value
reset to its default.

## 🧱 Components

`ui/common.slint` holds the shared pieces: `ActionButton` (text, enabled,
`primary` = accent-filled, `destructive` = red text; replaces std-widgets'
Button, which ignored the theme), `HeaderButton` (fixed width, for "< Back"
and "Settings"), `PageHeader`, and `Choice` (one option of a small set, the
chosen one accent-filled). Toggles, level bars and keys keep fixed shapes;
their colors are tokens (`knob`, `outline`, `accent`, `on-accent`).

| Light theme, keyboard page |
|---|
| ![](images/design-39/480x800-password-light-sky-comfortable.png) |

### Since #95

| File | Holds |
|---|---|
| `ui/icons.slint` + `ui/icons/*.svg` | `Icon { kind, color }`: Material Design Icons 7.4.47 (Pictogrammers Free License), drawn as images tinted with `colorize` |
| `ui/home.slint` | `IconButton` (round, icon only), `NavBar` (the bottom bar), `SceneChip`, `BigLevel` (the controls page's big slider) |
| `ui/tiles.slint` | `TileItem`, `DeviceTile`, `TileGrid` (rows with room headings), `FilterBar` (chips that scroll sideways) |
| `ui/devices.slint` | `DeviceRow` (the full card), now also `in-sheet` for the controls page |

Rounder shapes for the new surfaces: tiles, the hero card and `BigLevel`
use `radius-medium * 2`; chips and icon buttons are pills (`height / 2`).

## ⚠️ Gotchas

- **Text shrank when sizes became tokens.** The software renderer draws
  text from glyphs **pre-rendered at build time**, and Slint's compiler
  embeds only the font sizes it finds written as numbers in `.slint` files.
  With every size a `Theme` property it found none, and drew all text with
  the nearest smaller glyphs. Fix: `build.rs` reads `tokens.json`'s
  `typography` and sets `SLINT_FONT_SIZES`, the compiler's own way to add
  sizes. A new text size in `tokens.json` is picked up by the next build.
- **Slint functions can't loop** (`for` only exists in the element tree):
  lookups like "the accent's display name" are done in Rust.
- **White knob on a white card** (light mode): the level bar's knob has a
  1 px `outline` border.
- **Vector icons cost CPU** (#95): a `Path` is rasterized on every frame by
  the software renderer, ~10 % CPU idle on the DK2 for 20 icons. Use the
  SVG images in `ui/icons/` (rasterized at build time).
- **No emoji, no icon font**: the embedded font has only the glyphs in
  `Glyphs.extra` (see `theme.slint`); icons are images.
- **A shorter element is centred** (#95): a page made shorter for the bottom
  bar (`parent.height - nav-height`) slid down by half the difference until
  it got `y: 0`.
- **`Icon` inherits nothing**: a component inheriting `Rectangle` can't
  declare its own `color` property.

## ✅ Checklist for a UI change

1. New color/size/spacing? Add it to `tokens.json` **and** `theme.slint`
   (`Theme`) **and** `theme.rs` (`apply`), never inline.
2. Render every preset on the PC:
   `cargo run --release --manifest-path tools/ui_preview/Cargo.toml -- /tmp/p 480x800 1280x720 --preset light,emerald,compact`
3. `cargo test --release --manifest-path tools/ui_preview/Cargo.toml` runs
   `theme.rs`'s, `zones.rs`'s and `tiles.rs`'s tests (the UI crate can't
   link on the PC).
4. New `.slint`, `.rs` or icon file? List it in `ui-layer.bb`'s `SRC_URI`
   (`ui/icons/` is listed as a folder).
5. `make deploy-ui`, try it on the board, and check idle CPU:
   `p=$(pidof ui-layer); cat /proc/$p/stat` twice, 60 s apart (fields 14+15).
