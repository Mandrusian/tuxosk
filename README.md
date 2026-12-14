<p align="center"><img src="docs/banner.png" alt="TuxOSK: a swipe keyboard for Linux phones" width="100%"></p>

# TuxOSK

A fast on-screen keyboard for Wayland phones (phosh / phoc and KWin, postmarketOS). It's Gboard-style, with swipe typing, a number row, suggestions and autocorrect, and it replaces the stock phosh keyboard.

![letters](docs/letters.png) ![swipe](docs/swipe.png) ![terminal](docs/terminal.png)

## Features
- Swipe typing (SHARK2-style decoder), word suggestions, autocorrect
- Dedicated number row; likelihood-weighted tap targets (invisible bigger hitboxes for likely next letters)
- Terminal layout (Esc, Tab, Ctrl, Alt, arrows) chosen automatically for terminal fields
- Hold space: language picker, then keyboard settings (full-screen dialog)
- Word filters: slurs filtered by default (profanity is kept); add your own lists or block words from the keyboard
- Animations, with a Reduce motion setting; light theme; taller keys
- Hold the phosh home bar to show/hide

## Build
Needs cairo, glib/gio, wayland-client, xkbcommon, wayland-scanner, cmake, ninja.

    cmake -S . -B build -G Ninja && cmake --build build && ctest --test-dir build
    sudo cmake --install build        # or: cmake --install build --prefix ~/.local

To build and run only the portable core library and unit/snapshot tests on systems without Wayland (e.g. macOS):

    cmake -S . -B build -G Ninja -DBUILD_WAYLAND=OFF && cmake --build build && ctest --test-dir build --output-on-failure

## Use with phosh
    osk-select tux        # phosh starts TuxOSK
    osk-select stevia     # back to the stock keyboard
    osk-select status

## Use with KWin
KWin hands input-method-v1 and input-panel-v1 only to the keyboard it starts itself, so point it at the desktop file and TuxOSK picks the v1 backend on its own:

    kwriteconfig6 --notify --file kwinrc --group Wayland --key InputMethod /usr/share/applications/tuxosk.desktop

On KWin, text goes through the input method context and Enter, arrows and the terminal keys go as keysyms. Those keys work in terminals, but GTK text views currently ignore keys KWin injects this way, so Enter does nothing in GNOME Text Editor. KWin also scales the panel when the output scale is fractional, so it looks slightly soft at 2.7.

## Settings
Hold space and tap "Keyboard settings". Settings are stored in `~/.config/tuxosk/config`. Custom filters are one word per line in `~/.config/tuxosk/filters/<name>.txt`. Extra languages go in `~/.local/share/tuxosk/` as `<code>.txt` (word count lines).

## Licence
MIT. See NOTICE for the word list attribution.
