# 🔎 Linkscope

**See what a link really does before you click it.**

Linkscope pulls a link apart and shows you the tricks scammers hide in plain sight — the fake domain, the hidden `.exe`, the `@` decoy — then gives it a plain-English risk verdict. It also fingerprints files so you can check them against 70+ antivirus engines.

It's a single HTML file. No install, no sign-up, no server. **Everything runs on your device and nothing you paste is ever sent anywhere.**

![It runs in your browser](https://img.shields.io/badge/runs-in%20your%20browser-1c6f6a) ![No install](https://img.shields.io/badge/install-none-12784f) ![Offline](https://img.shields.io/badge/network-none-697080)

---

## Try it in 5 seconds
Download `index.html` and **double-click it**. That's it — it opens in your browser and works offline.

*(Want it live on the web? See "Put it on GitHub" below — GitHub can host it for free.)*

---

## What it checks

**Links** — Linkscope scores a URL 0–100 (Safe → Critical) and explains every warning sign it finds:

| Trick it catches | Example |
|---|---|
| Typosquatting | `paypa1.com`, `micros0ft.com` |
| The `@` decoy | `google.com@evil-server.ru` |
| Look-alike subdomains | `amazon.secure-login-verify.top` |
| Disguised letters (punycode) | `xn--pple-43d.com` |
| Direct program downloads | `.../setup.exe` |
| Bare IP addresses | `http://192.168.0.1/...` |
| Link shorteners hiding the target | `bit.ly/...` |
| High-abuse domain endings | `.zip`, `.top`, `.tk` |
| Plain (unencrypted) HTTP | `http://login...` |

**Files** — drop a file in and Linkscope shows its size, type, and **SHA-256 fingerprint**, flags dangerous file types, and links you straight to a VirusTotal lookup — all without uploading the file anywhere.

---

## The honest bit
Linkscope flags **risk**, it doesn't certify **safety**. A "Safe" score means "none of the usual scam tricks are present," not "guaranteed harmless." When something feels off, don't click — no tool beats that instinct.

---

## Put it on GitHub (and get a free live website)
1. Create a free account at [github.com](https://github.com).
2. Click **New repository**, name it `linkscope`, make it **Public**, click **Create**.
3. On the repo page, click **Add file → Upload files**, drag in `index.html`, `README.md`, and `LICENSE`, then **Commit**.
4. Go to **Settings → Pages**, set **Source** to `main` branch, and **Save**.
5. Wait a minute — your live site appears at `https://YOUR-USERNAME.github.io/linkscope/`. Share that link with anyone.

*(Bonus: on a live https:// page the file-fingerprint feature is fully unlocked in every browser.)*

---

## How it works
It's plain HTML, CSS, and JavaScript in one file — no frameworks, no build step. The link scorer is a set of transparent heuristics you can read in the `<script>` section; the file fingerprint uses the browser's built-in `crypto.subtle` SHA-256. There are no network calls except the "second opinion" buttons, which simply open VirusTotal in a new tab when *you* click them.

## License
MIT — see [LICENSE](LICENSE). Use it, change it, share it.
