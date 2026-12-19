# MouseAssist

A small macOS menu bar utility that does two things:

1. **Reverses the mouse wheel.** Only vertical scrolling from a regular mouse wheel is reversed;
   trackpads and Magic Mouse keep the system direction.
2. **Two-button drag gestures:** hold both mouse buttons down (press them together, in either
   order) and drag:

   | Gesture | System shortcut it fires |
   |---|---|
   | Drag up | Mission Control (⌃↑) |
   | Drag down | Application windows (⌃↓) |
   | Drag left / right | Move one Space left / right (⌃← / ⌃→) |

   Each direction can be switched, from the menu, to another macOS system shortcut from a fixed list:
   Mission Control, Application Windows, Show Desktop, Move Left/Right a Space, Move Focus to Next
   Window, Show Spotlight Search, Turn Dock Hiding On/Off, Switch to Desktop 1–9, or nothing.

   By default a gesture fires as soon as the drag covers 40 points in a clear direction; the rest of
   that drag is ignored. The menu can switch it to fire on release instead, and set the distance
   (20–80 points). Releasing both buttons before the distance is reached does nothing. When a Move
   Left/Right a Space gesture has no Space left to go to, that edge of the screen glows briefly.

   Ordinary clicks and single-button drags, left or right, still reach apps, so apps that use
   right-drag themselves keep it. To tell a two-button press from a one-button one, MouseAssist holds
   each press back until the other button joins, the button is released, the pointer moves more than
   5 points, or 80 ms pass, whichever comes first; then the press is posted again unchanged.

   Apps listed in `gestureExcludedBundleIDs` (`Sources/main.swift`, compiled in) get every button
   event untouched and with no wait while they are frontmost. It currently holds Kerbal Space Program.

Each feature, plus Launch at Login (off by default), can be toggled from the menu bar icon.
The interface follows the system language (English and Simplified Chinese).

## Build and install

Only source code is published; there are no prebuilt binaries. You need macOS 13 or later and the
Xcode command line tools.

```bash
xcode-select --install   # if not installed yet
git clone https://github.com/TerrestrisYE/MouseAssist.git
cd MouseAssist
./build.sh               # build, sign, copy to /Applications and launch
```

- `./build.sh --no-install` only builds `build/MouseAssist.app`.
- On first launch, enable MouseAssist under System Settings → Privacy & Security → Accessibility.
- Signing: if your keychain has an Apple Development certificate, it is used and the Accessibility
  grant survives rebuilds. Otherwise the app is signed ad hoc and has to be approved again after every
  build. Pick a certificate explicitly with `SIGN_ID="certificate name" ./build.sh`.

## Known limitations

- Gestures only send each system shortcut's macOS **default** key. If you turned the shortcut off or
  bound it to another key in System Settings, the gesture does nothing rather than typing a stray key
  into the frontmost app; the menu marks such shortcuts. Switch to Desktop 1–9 is off by default in
  macOS and has to be turned on under Keyboard Shortcuts → Mission Control first.
- Arbitrary key combinations cannot be assigned, by design (see SECURITY.md).
- macOS ignores ⌃↓ in fullscreen apps, so dragging down has no effect there.
- While Two-Button Drag Gestures is on, a mouse button press reaches apps up to 80 ms late if the
  pointer stays still and the button stays down (a quick click arrives on release, and a drag as soon
  as it moves 5 points). Apps that need instant presses (games) belong in the exclusion list; or turn
  the feature off from the menu.
- Apps that use a drag with both buttons held themselves no longer receive it.
- Detecting the last Space uses a private, read-only macOS Spaces call. If a future macOS changes it,
  the edge glow stops appearing; switching itself is unaffected.
- Horizontal scrolling is never reversed.
- With Universal Control, the wheel is not reversed while the pointer is on an iPad. Universal Control
  takes mouse input straight from the HID event system, below WindowServer and every event tap
  (session or HID level), so no event-tap utility such as MouseAssist, Scroll Reverser or LinearMouse
  can change what reaches the iPad. Instead, turn off Natural Scrolling on the iPad (Settings →
  General → Trackpad & Mouse) and the iPad reverses the wheel itself. In testing with macOS 27.2, the
  Mac's trackpad kept its direction on the iPad after that change. A trackpad connected to the iPad
  directly does follow the switch, because iPadOS uses one switch for both mouse and trackpad.
- The app exclusion list can only be changed in the source and rebuilt; scroll reversal still
  applies inside excluded apps.

## Security

See [SECURITY.md](SECURITY.md) for the design rules and the permissions involved.

## License

[PolyForm Noncommercial 1.0.0](LICENSE.md): you may use, modify and redistribute it for any
noncommercial purpose. This is a source-available license, not an OSI-approved open source license.
