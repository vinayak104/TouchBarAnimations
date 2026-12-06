# TouchBarAnimations

A lightweight, hardware-safe native macOS utility (`~1.3 MB` universal Apple Silicon + Intel binary, zero third-party dependencies) that turns your MacBook's OLED Touch Bar into an interactive canvas for smooth animations and custom animated text.

---

## Why Use TouchBarAnimations?

- **OLED Ambient Aesthetics:** Pure `#000000` black canvas keeps black OLED pixels completely off while luminous gradients, ribbons, and particles glow crisply at up to 60 FPS.
- **Custom Live Touch Bar Messages:** Display scrolling tickers, reminders, focus prompts, status labels, or personalized banners right above your keyboard.
- **Tactile & Interactive:** Tap or drag directly on the Touch Bar (or the live preview strip in the menu bar popover) to spawn glowing ripples and bend waves, particles, or letters.
- **System-Wide Presence (Optional):** Pin the animation across all apps so it remains visible while you browse, code, or present—not only when the app window is active.
- **Menu-Bar Lightweight:** Runs quietly from the top menu bar (`waveform.path` icon) with optional Dock icon hiding, an eco `30 FPS` mode, and automatic sleep/idle pausing.

---

## Included Animations & Themes

### Display Mode 1 — Visual Animations (8 Presets)
| Preset | Description |
| --- | --- |
| **Aurora** | Flowing multi-layered polar ribbons with subtle shimmer |
| **Neon Wave** | Harmonic synthesizer pulses with luminous bloom |
| **Liquid Plasma** | Silky multi-color interference plasma field |
| **Cyber Rain** | Horizontal neon meteor streaks with fading comet tails |
| **Fireflies** | Bioluminescent particle swarm attracted to touch/drag |
| **Spectrum** | Smooth OLED equalizer bars with floating peak-hold caps |
| **Lava Glow** | Soft morphing color orbs gliding across the bar |
| **Laser Scan** | Dual counter-sweeping phosphor scanner beams |

### Display Mode 2 — Animated Text (5 Styles)
| Style | Description |
| --- | --- |
| **Scroll** | Continuous smooth ticker with seamless wrap-around |
| **Wave** | Individual characters bobbing in a flowing sine wave |
| **Neon** | Breathing glow halo with a traveling highlight shimmer |
| **Type** | Character-by-character typewriter reveal with blinking cursor |
| **Bounce** | Smooth edge-to-edge glide with eased turnaround |

### Color Themes (7 Palettes)
`Aurora` • `Cyber` • `Sunset` • `Ocean` • `Emerald` • `Crimson` • `Prism`

---

## How to Change Animations

You can switch animations in several ways:

1. **Menu Bar Popover (Left-Click):**
   - Click the **waveform icon** (`waveform.path`) in the macOS menu bar.
   - Make sure the segmented mode switch is set to **Animations**, then click any of the 8 animation cards.
   - Use **Color Theme**, **Speed** (`0.25x–2.5x`), and **Glow** (`30%–100%`) to customize the look.
2. **Menu Bar Quick Menu (Right-Click):**
   - Right-click the menu bar icon to switch **Display Mode** or pick an animation directly from the dropdown menu.
3. **Directly on the Touch Bar:**
   - **Compact Switcher Pill:** Tap the small icon button on the right edge of the Touch Bar (`36pt` wide) to cycle to the next animation.
   - **Double-Tap Gesture:** Double-tap anywhere on the Touch Bar animation canvas to cycle presets—even if you hide the switcher pill in settings for a 100% edge-to-edge Touch Bar.
4. **Keyboard Shortcuts (Floating Window):**
   - Click the window icon (`macwindow`) in the popover header, then press `←` / `→` to cycle presets or `Space` to pause/resume.

---

## How to Show Text Animations

TouchBarAnimations has a dedicated **Animated Text** mode separate from the visual background animations:

1. Click the **waveform icon** in the menu bar to open the popover (or right-click it).
2. Switch the top segmented toggle from **Animations** to **Animated Text**.
   - *(From the right-click menu, select **Display Mode → Animated Text**.)*
3. Enter any message in the **Text Message** field (for example, `Focus Mode`, `Hello Touch Bar ✨`, or a reminder).
4. Adjust the font size (`11pt`–`21pt`) using the stepper beside the text field.
5. Choose one of the **5 Text Styles**: **Scroll**, **Wave**, **Neon**, **Type**, or **Bounce**.
6. Pick a **Color Theme**, **Speed**, and **Glow** intensity—or tap the Touch Bar switcher pill / double-tap the bar to cycle through the 5 text effects live.

---

## Options & Controls

- **Touch Bar Switcher Pill:** Toggle the compact `36pt` icon-only button on the Touch Bar on or off.
- **30 FPS Eco:** Caps frame rate at 30 FPS instead of 60 FPS for extra battery savings.
- **Pin Across All Apps:** Presents the Touch Bar system-wide (with a Control Strip tray icon) so your animation or text stays visible across all apps.
- **Show in Dock:** Switches between pure menu-bar accessory mode and regular Dock app mode.
- **Pause / Play:** Pauses rendering and dims the canvas to `35%` opacity.

---

## Hardware Safety & Power Efficiency

- **100% User-Space APIs:** Renders solely through standard macOS `AppKit`, `CoreGraphics`, and `QuartzCore` (`CADisplayLink`). No kernel extensions, IOKit hardware calls, SMC/fan modifications, or hardware brightness overrides are used.
- **OLED Protection:** Uses a pure `#000000` black background with continuous motion to avoid static pixel retention, and automatically dims to `35%` when paused.
- **Zero Idle Drain:** Automatically pauses rendering on `screensDidSleepNotification`, `willSleepNotification`, `sessionDidResignActiveNotification`, or when the view is hidden.

---

## Installation

1. Download **`TouchBarAnimations-v1.0-macOS.dmg`** from the [Releases](https://github.com/vinayak104/TouchBarAnimations/releases) page.
2. Open the `.dmg` and drag **TouchBarAnimations.app** into **Applications**.
3. Launch **TouchBarAnimations** from `/Applications`.
   > **Note (ad-hoc signed release):** If macOS Gatekeeper warns on first launch because the app is not notarized with a paid Apple Developer ID, right-click `TouchBarAnimations.app` → **Open**, or run:
   > ```zsh
   > xattr -cr /Applications/TouchBarAnimations.app
   > ```

---

## Requirements

- macOS 14.0 or later
- MacBook with a Touch Bar (Apple Silicon or Intel — universal binary)

---

## Support / Payment

If you enjoy **TouchBarAnimations** and would like to support development:

- **UPI ID:** `vinayakpatil1092@oksbi`

<img src="assets/upi-qr.png" alt="UPI QR Code" width="220" />
