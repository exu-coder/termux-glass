# Glass UI

A visual-only redesign of the Termux Android client. No shell, terminal-emulator,
or session behaviour is changed: the same binaries run, the same keys are sent,
the same settings apply.

## Direction

A night-desk instrument panel: quiet chrome, one bright surface, and a single
green accent that marks state instead of decoration.

- The terminal is the only fully opaque, fully saturated surface on screen. Everything
  else is a tinted pane over the backdrop.
- One accent (`#3DDC8C`) is reserved for live state: the cursor, the active session
  outline, the active extra key. It is never used for large fills or gradients.
- No glows, no gradient text, no emoji, no icon fonts. Icons are the existing
  vector drawables, tinted from theme attributes.
- All interactive rows and buttons are at least 48dp tall.

## What changed

| Area | Files | Change |
| --- | --- | --- |
| Palette | `res/values/colors.xml` | Graphite canvas, translucent white surfaces, one green accent |
| Window | `res/values/themes.xml`, `res/values-night/themes.xml` | Gradient backdrop, transparent system bars, edge-to-edge |
| Terminal | `res/layout/activity_termux.xml` | Floating rounded terminal card with hairline + specular edge |
| Drawer | `res/drawable/glass_drawer.xml`, `res/drawable/session_*.xml` | Frosted panel, rounded 14dp session rows, accent outline for the active session |
| Sessions | `res/layout/item_terminal_sessions_list.xml` | Mono 13sp, two-line ellipsis, 56dp rows |
| Keys | `res/layout/view_terminal_toolbar_extra_keys.xml`, `styles.xml` | Rounded 18dp key bar, transparent keys, accent press state |
| Input | `res/layout/view_terminal_toolbar_text_input.xml` | Mono 14sp, accent cursor and selection, muted hint |
| Scrollbar | `res/drawable/terminal_scroll_shape.xml` | 4dp translucent thumb |

New drawables: `glass_backdrop`, `glass_card_overlay`, `glass_drawer`,
`glass_terminal_surface`, `glass_toolbar`, `glass_session_selected`,
`glass_session_ripple`, `terminal_cursor`.

The terminal background itself stays the configured colour scheme background
(`#0B0F14` by default via the terminal properties), so colour themes still work.

## Package

The application id is `com.termux.ios`, so it installs alongside the official
Termux app instead of replacing it. Everything the app derives from its own
package name moves with it:

| Location | Value |
| --- | --- |
| `app/build.gradle` | `applicationId`, `manifestPlaceholders.TERMUX_PACKAGE_NAME` |
| `TermuxConstants.java` | `TERMUX_PACKAGE_NAME` (all paths are derived from it) |
| `res/values/strings.xml` (app and `termux-shared`) | `TERMUX_PACKAGE_NAME`, `TERMUX_PREFIX_DIR_PATH` |
| `res/xml/shortcuts.xml` | `android:targetPackage` |

**Caveat:** the official bootstrap binaries have `/data/data/com.termux/files/usr`
compiled into them. With the new id the app extracts its bootstrap into
`/data/data/com.termux.ios/files/usr`, so the shell will not start until a
bootstrap built for that prefix is used. Rebuilding it needs
[termux-packages](https://github.com/termux/termux-packages/wiki/Building-packages)
with `TERMUX_PACKAGE_NAME=com.termux.ios`. The Java package name stays
`com.termux` so no source imports change.

## Launcher icon

The launcher artwork is the purple glass plate with the penguin and the `>_`
prompt. It ships as:

- `mipmap-*/ic_launcher.png` — legacy square icon, 48–192px
- `mipmap-*/ic_launcher_round.png` — the same art inside a circular mask
- `drawable-*/ic_launcher_foreground.png` — adaptive foreground, 108–432px
- `mipmap-anydpi-v26/ic_launcher*.xml` — adaptive icon with a `#0B0F14` plate
  and the existing `>_` vector as the monochrome layer

Source art: `termux.png` in the repository root.

## Build

Requires JDK 17+ and the Android SDK with platform 36 and NDK 29.0.14206865.

```sh
printf 'sdk.dir=/path/to/android-sdk\n' > local.properties
JAVA_HOME=/path/to/jdk-21 ./gradlew assembleDebug
```

The APK lands in `app/build/outputs/apk/debug/`.

## Limits

- Glass is simulated with layered translucent drawables; there is no live backdrop
  blur, because the terminal must stay sharp and redraw cheaply while scrolling.
- Light theme inherits the same glass values, so the app is designed dark-only in
  practice.
