# 🇫🇷 TLScontact Visa RPA Monitor (Auto-Sniper)

![Version](https://img.shields.io/badge/Version-5.8-blue.svg)
![Platform](https://img.shields.io/badge/Platform-Tampermonkey-success.svg)
![Status](https://img.shields.io/badge/Status-Active-brightgreen.svg)

A highly robust, full-link Robotic Process Automation (RPA) script designed to monitor, filter, and auto-book French Schengen visa appointments on the TLScontact portal. 

Built to survive extreme edge cases—including macOS screen sleep, Chrome background tab throttling, Next.js DOM hydration quirks, and Cloudflare WAF rate limiting—this is not just a scraper; it's a **resilient, headless-capable state machine**.

---

## ✨ Key Features for Users

* **🤖 Full-Link RPA (Zero-Touch Navigation):** From the login portal to the calendar page, the script automatically navigates through travel groups and service level selections. It even supports **Dual-Workflow**: seamlessly handling both fresh bookings and rescheduling (auto-clicking `Change` -> `Yes`).
* **⚡ Auto-Sniper with Preferences:** Found a slot? The script will automatically lock it and click "Book". You can set your preferred time range (e.g., `07:30 - 15:30`) and toggle whether to accept high-priced "Prime Time" slots.
* **📱 Pristine Telegram Reports:** Ditch the messy JSON logs. Receive beautifully formatted, date-grouped Telegram alerts cleanly separating 🟢 Standard (Free) and 🟠 Prime (Paid) slots.
* **🛡️ 7x24 Background Insomnia Mode:** Safely lock your screen or switch tabs. The script bypasses OS-level sleep and browser throttling mechanisms to keep ticking at 1-second precision.
* **🧯 Cloudflare Auto-Halt:** Detects `Error 1015` (Rate Limited) and executes an emergency halt to protect your IP from long-term bans.
* **🪟 Draggable Mini-UI:** A non-intrusive, draggable, and collapsible control panel whose position persists across page reloads.

---

## 🛠️ Engineering Highlights (For Developers & Tech Leads)

During the development of this script, we encountered severe OS and browser-level restrictions. Here is how we bypassed them to achieve commercial-grade robustness:

### 1. Defeating OS Screen Sleep & Background Throttling
* **The Problem:** When macOS sleeps or Chrome backgrounds a tab for >5 mins, the JS V8 engine aggressively throttles `setInterval` to 1 tick per minute, or suspends the render pipeline entirely, causing the script to "die" silently.
* **The Solution:** 1. **Web Worker Event Loop:** We decoupled the core heartbeat from the main thread. A `Blob`-generated `Web Worker` acts as an isolated clock, firing a `postMessage('tick')` every second to forcefully wake the main thread.
  2. **Audio Wake Lock (Web Audio API):** We initialized a hidden `AudioContext` playing a near-zero gain square wave. This tricks the OS into elevating the tab's priority to a "media-playing process", granting it immunity from deep sleep mechanisms.

### 2. Headless DOM Parsing vs. React/Next.js Hydration
* **The Problem:** To survive screen locks, we couldn't use `innerText` (which returns `""` when the CSS Render Tree is suspended). Switching to `textContent` solved the sleep issue but caused a critical bug: it ingested hidden `<script>` tags containing localization dictionaries, triggering false "Session Expired" loops. Furthermore, Next.js merged hidden `sr-only` tags with visible text, breaking standard Regex boundaries (e.g., `\b\d{2}:\d{2}\b`).
* **The Solution:** * We implemented the **`TreeWalker` API** for surgical text extraction. It traverses the DOM tree purely in memory, strictly accepting `NodeFilter.SHOW_TEXT` while explicitly rejecting `SCRIPT` and `STYLE` nodes. 
  * We removed Regex `\b` boundaries and utilized `.closest()` DOM traversal to accurately map nested time slots to their respective parent Date containers, purely from memory, without relying on unreliable JSON API payloads.

### 3. URL-Based State Machine & Anti-Misfire
* **The Problem:** Single Page Applications (SPAs) load asynchronously. Firing `element.click()` immediately upon URL change often hits unhydrated React components, resulting in a "misfire." Using `setTimeout` for delays is fatal due to the aforementioned background throttling.
* **The Solution:** We implemented a **Tick-Driven State Machine** relying on the Web Worker's heartbeat. If a click is executed (e.g., clicking `Select`), the state locks (`__tls_click_attempted = true`). If the URL hasn't changed after 4 ticks (4 seconds), the lock resets and it clicks again. This guarantees eventual consistency without blocking the event loop.

---

## 🚀 Installation & Usage

1. **Install Tampermonkey:** Install the browser extension for [Chrome](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo) or [Edge](https://microsoftedge.microsoft.com/addons/detail/tampermonkey/iikmkjmpaadaobahmlepeloendndfphd).
2. **Install the Script:** 👉 <kbd>**[Click Here to 1-Click Install](https://raw.githubusercontent.com/zyyppp1/TLS-France-Visa-Slot-Searcher-Tampermonkey/main/tls-visa-monitor.user.js)**</kbd>
   
   *(Tampermonkey will automatically detect the script and prompt you to install it).*

3. **Configure Telegram Bot:**
   * Talk to [@BotFather](https://t.me/BotFather) on Telegram to create a bot and get the `Token`.
   * Talk to [@userinfobot](https://t.me/userinfobot) to get your `Chat ID`.
4. **Start the Engine:**
   * Go to the TLScontact Base URL (e.g., `https://visas-fr.tlscontact.com/en-us/country/gb/vac/gbLON2fr`).
   * The UI panel will appear. Paste your Token and Chat ID.
   * Set your preferences (Time range, Auto-book, Prime slots).
   * Click **"▶️ 开始 (Start)"**.

---

## ⚠️ Disclaimer

This tool is strictly for **educational and personal use**. 
* Do not set the refresh rate too low (Recommended: 130s - 180s), or you will trigger Cloudflare's WAF (`Error 1015`) and get your IP temporarily banned. 
* The developers are not responsible for any account bans, missed appointments, or financial losses incurred by using this script. Use at your own risk.