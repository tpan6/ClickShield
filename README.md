# ClickShield

A Windows tray app that keeps an eye out for scam pages while you browse.

Every 30 seconds (you can change that) it takes a screenshot, reads the URL from your browser's
address bar, grabs the text of the page and sends all of it to OpenAI's `gpt-5.4-nano`. The model
gives back a score from 0 to 10 plus a short reason. Low scores stay quiet. High scores put a
warning in front of you that you can't miss.

| Score | What happens |
|---|---|
| 0 | Nothing. Tray icon stays green. |
| 1-3 | A small Windows notification in the corner. |
| 4-6 | A dialog over the page with the reason. You can still continue if you want. |
| 7-10 | Full-screen red overlay and an alert sound. Mouse and keyboard are blocked until you dismiss it (the button shows up after 3 seconds, and it lets go by itself after 60). |

Things it looks for: fake login pages (banks, PayPal, Google, Microsoft), fake shops, "call
Microsoft support" pop-ups and fake virus warnings, crypto and investment scams, "you won" pages,
fake download or update prompts, and lookalike domains like `arnazon.com` or
`paypal.com.evil.xyz`. Normal stuff like your desktop, a code editor or the real google.com should
score 0.

## Install

There's no installer attached to the release yet, so for now either run it from source or build
the installer yourself. Windows 11, Python 3.11+. Windows 10 probably works but I haven't tried it.

**From source**

```powershell
git clone https://github.com/tpan6/ClickShield
cd ClickShield
pip install -e .
python -m clickshield
```

The first launch opens a setup wizard that asks for an OpenAI API key
([get one here](https://platform.openai.com/api-keys)) and how often to scan.

**Build the .exe and installer** (needs [PyInstaller](https://pyinstaller.org/) and
[Inno Setup 6](https://jrsoftware.org/isinfo.php))

```powershell
.\installer\build.ps1
```

You get `dist\ClickShield\ClickShield.exe` (portable) and `dist\ClickShield-Setup-0.1.0.exe`. The
installer puts it in `%LOCALAPPDATA%\Programs\ClickShield` and doesn't ask for admin.

## Using it

Right-click the shield in the tray (it might be hiding under the `^` arrow):

- **Scan Now** runs a scan right away. The icon goes blue while it works.
- **Pause / Resume Monitoring**. Nothing is captured while paused, so pause it for banking,
  medical stuff or when you're sharing your screen.
- **Dashboard** shows your last 200 scans with the screenshot, URL, score and the model's
  explanation. You can filter by severity and clear it all.
- **Settings**: API key, OpenAI or OpenRouter, scan interval (5 s to 5 min), alert sound, checking
  URLs you paste from the clipboard, and start with Windows.

Icon colors: green = last scan was clean, blue = scanning, orange = something low or medium,
red = something bad.

## Privacy

Each scan sends a JPEG screenshot (max 1280x720), the URL and the stripped page text to OpenAI over
HTTPS. There's no ClickShield server in the middle. Scan history and screenshots stay on your
machine in `~/.clickshield/`, and the API key is kept in Windows Credential Manager, not in a text
file. OpenAI's API terms say API inputs aren't used for training.

## Cost

`gpt-5.4-nano` is cheap. One scan is well under a tenth of a cent, so a few hours of browsing a day
at the default 30 s interval comes out to under a dollar a month.

## How it's put together

One Python process with a PyQt6 UI. A background `QThread` runs the capture loop: `mss` for the
screenshot, Windows UI Automation to read the address bar (Chrome, Edge, Brave, Firefox, Opera,
Vivaldi, no extension needed), `requests` for the page text, then the OpenAI SDK. The result goes to
a warning manager that picks the toast, the dialog or the blocking overlay.

```
clickshield/
  core/        capture, analyzer (API call + parsing), scoring, history, monitor thread
  ui/          tray, dashboard, toast, overlay dialog, blocking overlay, setup wizard
  config/      settings and defaults
  utils/       credential store, autostart, sound, logging
  resources/   icons, alert sound, and the system prompt (prompts/scam_analysis.txt)
installer/     PyInstaller spec, Inno Setup script, build.ps1
tests/
```

## Tests

```powershell
pip install -e ".[dev]"
pytest tests/ -v
```

These cover the scoring and the response parser. The Win32 / UI Automation parts only get tested by
hand.

## Todo

- [ ] allowlist for sites you trust
- [ ] export history to CSV
- [ ] browser extension for faster URL capture
- [ ] local model option so nothing leaves your machine
- [ ] macOS

## License

MIT, see [LICENSE](LICENSE).
