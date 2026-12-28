<p align="center"><a href="../README.md">简体中文</a> &nbsp;·&nbsp; <a href="../guides/zh-Hant.md">繁體中文</a> &nbsp;·&nbsp; <b>English</b> &nbsp;·&nbsp; <a href="../guides/ja.md">日本語</a> &nbsp;·&nbsp; <a href="../guides/ko.md">한국어</a> &nbsp;·&nbsp; <a href="../guides/fr.md">Français</a> &nbsp;·&nbsp; <a href="../guides/es.md">Español</a> &nbsp;·&nbsp; <a href="../guides/ru.md">Русский</a></p>

<img width="100%" src="../media/en/cover.png" alt="PanelPeak · Display controls for Mac">

<p align="center"><a href="https://panelpeak.pages.dev/en/">PanelPeak ↗</a> &nbsp;·&nbsp; <a href="https://github.com/yh3434/PanelPeak/releases/download/v0.9.1/PanelPeak-0.9.1-Universal.zip">↓ Download Universal ZIP</a> &nbsp;·&nbsp; <a href="https://github.com/yh3434/PanelPeak/releases/tag/v0.9.1">v0.9.1</a> &nbsp;·&nbsp; <a href="https://panelpeak.pages.dev/en/download/">How to install</a> &nbsp;·&nbsp; <a href="#license">Buy &amp; Activate</a></p>

# PanelPeak · Display controls for Mac

Adjust brightness, text size and refresh rate for each Mac display. Try a mode for 15 seconds. Leave it unconfirmed and it switches back.

**Public beta 0.9.1 (91)** · macOS 13.0+ · Apple silicon and Intel · 8 languages

**7-day free trial · CNY 29 once · One payment per Mac**

> Ad hoc signed and not notarized. Read the installation notes before opening. [Apple’s security guide](https://support.apple.com/en-us/102445)
>
> The Universal build targets macOS 13 or later. Switching and restoring virtual modes was tested on Apple silicon. Intel has build verification only. Physical backlight, DDC/CI, HDR and adapter compatibility still need hardware testing.

## 0.9.1 · Return to normal mode without restarting

Fixed an issue that could trigger Safe Start after a normal quit. PanelPeak still pauses automation and hardware controls after an unexpected exit.

If you see the warning after upgrading, open the Quick panel from the menu bar and click “Restore Normal Mode”. The same button appears at the top of the main window. Virtual displays and resolutions stay in place, and manually paused rules stay paused.

> Using a Mac mini remotely? Quitting the old version closes its virtual displays. Make sure you have another way to connect or local access before you quit and replace the app.

## Inside PanelPeak

Screenshots of the Mac app with sample displays and readings.

<p align="center"><img width="45%" src="../media/en/home.png" alt="Quick panel"> &nbsp; <img width="45%" src="../media/en/dark.png" alt="Quick panel ◐"></p>

**Quick panel** · Drag down from the menu bar icon to preview brightness. Release to apply or click a number to type an exact value.

**Text ruler** · Compare the same line of text at two sizes. Save two modes as favorites to switch back and forth.

<img width="100%" src="../media/en/modes.gif" alt="Quick panel · Text ruler · Keep this change?">

### Layout & mirroring

Drag the displays into place and see where your pointer can cross. Test a layout or mirror arrangement before keeping it.

<img width="100%" src="../media/en/layout.png" alt="Layout &amp; mirroring">

### Workspaces & rules

Save different settings for home and work. When you reconnect, review which displays match and what will change.

<img width="100%" src="../media/en/desks.png" alt="Workspaces &amp; rules">

### Virtual displays

Create a separate desktop for presenting or sharing. On compatible secondary displays, try mirroring from a virtual HiDPI display.

<img width="100%" src="../media/en/virtual.png" alt="Virtual displays">

## Guides

[Adjust an external display](https://panelpeak.pages.dev/en/guides/brightness/) · [Make text larger and sharper](https://panelpeak.pages.dev/en/guides/hidpi/) · [Create a virtual display](https://panelpeak.pages.dev/en/guides/virtual/) · [Recover after a mode switch](https://panelpeak.pages.dev/en/guides/recovery/)

**Recover after a mode switch** · During a mode trial, press Esc or click “Revert”. If the picture goes black, keep the cables connected and let the 15-second timer expire. If a menu bar is visible, right-click the icon and choose “Recover”. Review display identities and recovery history in “Diagnostics & recovery” before applying a saved configuration. Hold Shift when launching the app to pause automation and hardware controls. The timer protects specific display changes only. If the monitor lost power, switched inputs or was unplugged, use its own controls and check the cables. Once the picture looks right, click “Restore Normal Mode” in the Quick panel. If settings cannot be read, restore a backup or import a valid settings file first.

## Download and install PanelPeak

[PanelPeak-0.9.1-Universal.zip](https://github.com/yh3434/PanelPeak/releases/download/v0.9.1/PanelPeak-0.9.1-Universal.zip) · 6880967 bytes · [SHA256SUMS.txt](https://github.com/yh3434/PanelPeak/releases/download/v0.9.1/SHA256SUMS.txt) · [Release notes](https://github.com/yh3434/PanelPeak/releases/tag/v0.9.1)

SHA-256  `0b14060f6fc4f84976f61826c8f3c03f504535e1543b7f17b702d19e6a32d5d8`

Save the ZIP and checksum file together. Open Terminal in that folder and run the command below. Look for OK next to the filename. Stop if verification fails.

```sh
shasum -a 256 -c SHA256SUMS.txt
```

1. Verify the source and SHA-256 first. Before updating, export your settings, quit the previous version and keep a copy of it.
2. Unzip and move PanelPeak to Applications. This build lacks Developer ID signing and Apple notarization. macOS may block it. Read Apple’s safety guidance first. Don’t run it if you cannot confirm the source. [Apple’s security guide](https://support.apple.com/en-us/102445)
3. Click the display icon in the menu bar. Review your screens and available modes before starting the trial.

Grant permissions as needed. PiP and streaming may need Screen Recording, and some key controls need Accessibility. Software audio processing requires macOS 14.2 and compatible output. Control Center integration requires macOS 26.

Physical modes depend on macOS and the connection. Virtual HiDPI adds options on some secondary screens. This version does not override EDID, write monitor firmware, force RGB or VRR, or boost XDR beyond system limits.

<a id="license"></a>

## Buy & Activate

**CNY 29 once · One payment per Mac**

The 168-hour trial starts when you click “Start 7-day free trial” in “Buy & Activate”. It never renews automatically.

1. Test your monitor, cable and dock first. If it works for you, select “Write purchase email”. Check the device ID and send the email.
2. Wait for payment instructions by email. Once payment is confirmed manually, your code goes to the same address. If you’ve paid, don’t pay again.
3. Paste the entire code into the app and click “Activate”. Verification works offline on your Mac. Keep your purchase email and order number.

Your settings stay after the trial. You can still recover displays and stop tasks. Use “Recover or transfer” with the original order number for a lost code or a transfer. Retire the old activation first. Transfers are handled manually.

## Privacy

Display settings, workspaces, trial and activation records stay on this Mac. The device ID is a product-specific digest. The purchase email template excludes the raw serial number.

The seller receives your address and message when you send the email. Order and device records support payment checks, reissues and transfers. Reply to the original email with order or data questions.

[Privacy](https://panelpeak.pages.dev/en/privacy/)

## Report an issue

GitHub issues are public. Remove email addresses, device IDs, orders, activation codes and unredacted logs or screenshots.

[Report an issue](https://github.com/yh3434/PanelPeak/issues/new/choose)
