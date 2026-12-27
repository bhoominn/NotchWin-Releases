# NotchWin

A notch for the top of your Windows screen. A small pill shows the time and battery; hover it for quick
pages, open it for a full workspace. Smooth, true-black, and light on your PC (typically under 20 MB of memory when idle).

**Download:** the latest `notchwin.exe` is on the [Releases](../../releases/latest) page.
**Free to use.** An optional Pro key unlocks more: [NotchWin on Gumroad](https://bhoominn.gumroad.com/l/notchwin)

## Install

**Easiest:** download `NotchWin-Setup-<version>.exe` from [Releases](../../releases/latest) and run it. It installs
for your account only (no administrator rights) and can start NotchWin with Windows.

**Or by hand:**

1. Download `notchwin.exe` from [Releases](../../releases/latest).
2. Create the folder `%LOCALAPPDATA%\Programs\NotchWin` (paste that into the File Explorer address bar)
   and put `notchwin.exe` in it.
3. Double-click it. The notch appears at the top of your screen and a tray icon is added.

That is all: NotchWin works without a license key. If you have a Pro key, see [License](#license) below.

Put it in that folder if you want automatic updates: only the copy in `%LOCALAPPDATA%\Programs\NotchWin`
updates itself. No administrator rights are needed. Windows may show a SmartScreen warning the first time
because the app is new; choose **More info > Run anyway**.

Requires Windows 10 or 11.

## Using it

| What | How |
|---|---|
| **Pill** | Always there: the clock in the middle, your battery on the left, music bars or an alert on the right when there is something to show. |
| **Glance** | Hover the pill. Scroll the mouse wheel (or swipe sideways) to change pages. Moving away closes it. |
| **Deck** | Click the button in the Glance header, press <kbd>Win</kbd> + <kbd>`</kbd>, or click the tray icon. <kbd>Esc</kbd> or a click outside closes it. It opens on the tab you used last, even after a restart. Clicking a Glance page that has its own tab (to-do, water, world, calendar...) opens that tab. |
| **Menu** | Right-click the notch or the tray icon. |

If <kbd>Win</kbd> + <kbd>`</kbd> is taken by another program, use <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>N</kbd>.

## What it does

- **Clipboard history:** text, links, code and images you copy, colour-coded by kind (links in blue with their site
  name), searchable, click to copy back. Items that
  password managers mark private are never recorded, and you can pause recording from the menu.
  - **Clipboard peek:** copy a timestamp, colour, JWT, UUID, IP address, file path or Base64 and the pill says what
    it is for a few seconds (the date, a colour swatch, when a token expires, the decoded text...).
  - **Secret guard:** API keys, tokens, private keys and passwords you copy are never saved in the history; the pill
    warns you and the clipboard is cleared after a minute unless you copy something else. (Windows' own Win + V
    history may still keep them.) Both can be turned off in **Deck > Settings > Clipboard**.
- **Prompts, pasted anywhere:** keep the text you type again and again (AI prompts, replies, snippets) in the Deck's
  **Prompts** tab. Press <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>P</kbd> in any app, type a few letters and press
  Enter: the prompt is typed where your cursor was. `{date}`, `{time}` and `{clipboard}` are filled in, and what you
  had copied comes back a moment later. Prompts save while you type and are stored encrypted.
- **Screen capture:** press <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>S</kbd>, the camera button in the Glance header, or
  right-click > **Capture the screen**. Drag a box or click a window, mark it up with arrows, boxes, text or a pen,
  then Copy, Save (to Pictures\NotchWin) or put it on the Shelf. Nothing is uploaded.
- **Tools tab** in the Deck:
  - **Teleprompter:** write a script and press **Present**. The pill becomes a reading band right under your webcam
    and **follows your voice**: the line you are reading stays bright in the middle, it waits when you pause, and it
    finds you again when you skip ahead. Works for scripts in English, German, French and Spanish when Windows has
    speech recognition for that language; otherwise, or with the band's microphone button off, it scrolls at the speed
    you choose. <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>Space</kbd> pauses. Screen sharing, recordings and screenshots
    don't show it.
  - **Eye care** (off until you turn it on): 20-20-20 breaks on the pill that never interrupt a call, a focus
    session or a fullscreen game, and a warmer, dimmer screen in the evening (also right-click > **Warm screen**).
    Use this or Windows' Night light, not both.
  - **Whiteboard:** sketch with a pen, highlighter, arrows, boxes and text; **Copy image** puts just what you drew
    on the clipboard. The board is kept between runs.
  - **Disk Space** (see Space below).
- **Camera and microphone light:** a green dot on the pill while an app uses the camera, orange for the microphone,
  and a short note naming the app when it starts.
- **File shelf:** drag files onto the notch to park them, drag them out to any app later.
- **Tray tab:** every shelved file in one grid, with image tools right on the tile:
  - **Convert** an image between PNG, JPG and BMP (the original is never changed).
  - **Compress** a PNG or JPG without changing a single pixel (**Exact**), or shrink a PNG much further with
    **Tiny**, which reduces its colours the way TinyPNG does. The result is saved as a new file next to the original.
- **Music:** controls, album art, progress and synced lyrics for whatever is playing in Windows.
- **Alerts on the pill:** volume, brightness, Caps Lock, charger, battery, network and Bluetooth, plus your
  Windows notifications (shown in the Deck's Alerts tab).
- **AI usage:** how much of your Claude, Codex, Cursor and Grok limits you have left, and a click to open each app.
- **To-do list, focus timer and a water reminder.** The focus timer is a Pomodoro with focus, short break and
  long break; it waits for you when time is up. During a focus session the pill shows the time left, with a red
  focus mark, instead of the clock.
- **Calendar:** a month view with public holidays for your country (chosen in **Deck > Settings > Calendar**).
  Hover a day to light up its holidays, or a holiday to light up its day.
- **Clock and world clock:** several clock styles, and up to 8 cities.
- **System:** live CPU and RAM usage, and a **RAM cleaner** button that gives back unused memory (it never closes anything).
  A CPU graph of the last minute, the programs using the most memory, and (on laptops) your battery: how long since
  you last charged, how long you have run on battery this session, and a graph of how fast it drains.
  Click the **×** next to a program twice to end it (Windows' own programs can't be ended from here), or the
  small pulse icon to open Task Manager.
- **Space: see what fills your drive.** Click **Disk space** in the System tab, or right-click > **Space**. It opens
  full screen in its own window:
  - **Storage:** how full each drive is, the biggest places on it, and ways to free up space (old installers in
    Downloads, big files you haven't touched in a year, duplicate files, the Recycle Bin). Explore every folder
    biggest first, see a map of a folder, or browse **Files by type** (videos, pictures, music, documents, archives,
    design files, code and data). **Duplicate files** are checked byte by byte, sorted by type, and **All copies**
    shows every copy in File Explorer. Tick several items and move them to the Recycle Bin at once.
  - **Apps:** your installed apps with their icons, biggest first. **Uninstall** runs the app's own uninstaller,
    then shows what it left behind (folders, shortcuts, settings) for you to review. **Find old leftovers** finds
    traces of apps you removed before. Click an app to see what it keeps on your PC first.
  - **Safe by design:** nothing is deleted outright. Files go to the Recycle Bin, removed settings are backed up
    first and **Restore** puts them back for 30 days, and Windows and app files are hidden and protected.
    Choose a folder to look through and the last three stay as cards; several drives can be scanned at once.
- **Dev tab:** a calculator and developer tools, all running on your PC (nothing you type is sent anywhere or stored).
  - **Calculator:** a keypad with a live answer, brackets, square root, powers, sin, cos, tan, logs, memory keys
    and a history you can click to bring a sum back. Percent works like a real calculator (`200 + 10%` is 220).
    You can also just type on your keyboard.
  - **JSON** (format or minify), **Base64** and **URL** (encode or decode), **JWT** (read the header and
    payload and see when it expires), **UUID** (a fresh random one) and **Hash** (MD5, SHA-1, SHA-256, SHA-512).
  - **Ports:** the dev servers running on your PC (Node, Python, databases, Docker...), with the project they belong
    to and whether they are open to your network. **Open** opens one in the browser, **End** (click twice) stops it.
- **Tell me when it's done:** click the bell next to a program in **Dev > Ports** or the System tab's memory list and
  the pill tells you when it finishes and how long it ran (or its exit code if it failed). Handy for long builds and
  exports.
- **GitHub, Vercel and Cloudflare status**, in the same Dev tab. Connect each one by creating a token on its
  website and pasting it (the Dev tab links to the right page and lists the permissions to give):
  - **GitHub:** your most recently pushed repositories with their open pull requests and whether CI is passing,
    and your activity over the last 30 days. Click a repository to open it.
  - **Vercel:** the latest deployment of each of your projects, and whether it is ready, building or failed.
  - **Cloudflare:** the same for your Cloudflare Pages projects.
- **Gumroad sales and RevenueCat subscriptions**, in the same Dev tab. Connect each by pasting a token or key
  (the Dev tab explains where to create it and what to type in the forms):
  - **Gumroad:** sales for today, the last 7 days and the last 30 days, for all products or one at a time.
    Customer names and e-mail addresses are never read.
  - **RevenueCat:** active subscriptions, trials and revenue. Connect up to 3 projects (one key each) and
    view them together or one by one. **Disconnect** removes only the project you chose.
- **Sales card on the Home tab:** all your connected stores in one total, with a bar showing each store's share
  and a row for Gumroad and RevenueCat. Click a row to open that store in the Dev tab. Totals are added up only
  when they are in the same currency.
- **Sale and subscriber alerts:** a green alert on the pill when a new Gumroad sale or a new RevenueCat
  subscriber arrives. Nothing is announced for what was already there when you connected.
- **Status dot and failure alerts:** a dot on the pill is red when something is failing, amber while a build or
  deployment is running and green when everything passes (it shows only while one of these is connected), and the
  pill tells you when a repository's CI or a deployment starts failing.
- **Background checks:** while a service is connected, NotchWin reads it every 10 minutes so the dot and the
  alerts stay current. Turn this off in **Deck > Settings > General > Background checks**; the dot and alerts
  then update only when you open the Glance or the Dev tab.
- **Stays out of the way:** it hides while a fullscreen app or game is in front, and fades away over
  browser tabs at the top of the screen until you pause on the top edge.

**Themes** (Pro): in **Deck > Settings > Theme**, choose Graphite, Aurora, Ocean or Accent Glass (your Windows accent
colour), which show your blurred wallpaper through the notch, or Frost, a light one. Black is the default.

**Language:** English or Japanese (a first draft), in **Deck > Settings > General > Language**; it follows Windows
by default and switches at once. The tool windows (Space, Capture, Whiteboard) are still in English.

**Your own shortcuts:** in **Deck > Settings > Shortcuts**, give any Deck tab its own keyboard shortcut (for
example Ctrl + Alt + M for Media) and it opens straight to that tab from anywhere; press it again to close.
If another program already uses a combination, NotchWin tells you and keeps the old one.

Everything can be arranged in **Deck > Settings**: hide, show and reorder pages, tabs and cards (drag a chip, or use its arrows), change the
clock, sleep and glow delays, and more. You can also pick the monitor and the gap from the top edge from the
right-click menu.

## License

NotchWin is free to use without a key. A key from Gumroad (a one-time purchase, no subscription) unlocks **Pro**: the
teleprompter, eye care, the whiteboard, the themes, and GitHub, Vercel, Cloudflare, Gumroad and RevenueCat with their
Sales card, status dot and alerts. Choose any Pro feature, or **Deck > Settings > License**, then click **Paste**, and
the key is activated for this PC. To move Pro to another PC, use **Deck > Settings > License > Remove from this PC** first (or "Move it
here" on the new PC, up to 2 moves a month). Lost your key? Find it in your [Gumroad library](https://gumroad.com/library).

One key works on one PC at a time. NotchWin checks the license quietly once a day and keeps working offline
for up to 14 days; after that Pro asks you to reconnect. Keep your PC's date and time correct: if the clock is
set back, Pro locks until it is right again. Everything free keeps working.

## Updates

NotchWin checks for a newer version about 45 seconds after it starts and then once a day. A new version is
downloaded, verified and swapped in quietly; it takes effect the next time NotchWin starts. Nothing
interrupts you.

- Check by hand: **Deck > Settings > About > Check for updates**, or right-click > **Check for updates now**.
- Use it right away: once a new version is downloaded, the button becomes **Restart now** (or right-click >
  **Restart to update**). NotchWin closes and opens again on the new version.
- Turn it off: right-click > untick **Update automatically**.
- Or download the newest `notchwin.exe` from [Releases](../../releases/latest) and replace the old one
  (quit NotchWin first from the right-click menu).

## Privacy

NotchWin keeps your data on your PC. There is no account to create and no tracking or analytics. Clipboard history, to-dos and the license are stored encrypted for your
Windows account only. It connects to the internet only to:

- check and renew your license, and look for updates;
- fetch song lyrics (title, artist, album and length only, from lrclib.net);
- read your AI usage from each tool's own service, using the sign-in that tool already has (never stored or sent anywhere else);
- show the maker's other apps in **Settings > About** (a plain download of a list, nothing about you is sent);
- read your GitHub, Vercel, Cloudflare, Gumroad or RevenueCat data from `api.github.com`, `api.vercel.com`,
  `api.cloudflare.com`, `api.gumroad.com` or `api.revenuecat.com`, but only for a service you connect. The token you paste is checked with that service,
  kept only if it is accepted, stored encrypted for your Windows account only, and sent to that service and
  nowhere else. **Deck > Dev > Disconnect** deletes it.

Prompts, scripts and the whiteboard are stored encrypted for your Windows account. Clipboard peek, Ports and the
camera and microphone light work entirely on your PC.

The teleprompter uses your microphone only while it follows your voice: from the countdown until the script pauses, ends
or closes. Windows' own offline speech recognition matches your words on your PC; nothing is recorded, stored or sent.
The microphone button on the band turns this off.

Space reads your drives and installed apps only on your PC: file names, sizes and what it finds are never sent
anywhere or logged.

It does not log your keys or tokens, and it uses no keyboard hook.

## Start with Windows / quit / uninstall

- **Start with Windows:** right-click > **Start with Windows**. New users are also asked once, on the pill.
- **Hide the notch:** right-click the notch or the tray icon > **Hide notch**. It shrinks to a thin line at the top of
  the screen; click the line (or the tray icon) to bring it back.
- **Quit:** right-click > **Quit NotchWin**.
- **Uninstall:** turn off *Start with Windows*, quit, then delete `%LOCALAPPDATA%\Programs\NotchWin`.
  Settings and data live in `%APPDATA%\NotchWin` and `%LOCALAPPDATA%\NotchWin`; delete them too for a clean removal.

## Help

If something does nothing, the log at `%LOCALAPPDATA%\NotchWin\debug.log` usually says why. Email
[bhoominn@gmail.com](mailto:bhoominn@gmail.com?subject=NotchWin) and include the last few lines of it.
