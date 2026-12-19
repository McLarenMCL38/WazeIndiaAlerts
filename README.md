# 🇮🇳 India Traffic Digest

Live Regional & City Highway Intelligence across **68 Major Indian Cities & 6 Zones**, paired with a calm, high-signal **2-Hour Telegram Regional Digest**.

---

## ✨ Credits

* **Original Idea, Product Direction & Iterative Improvements:** **McLaren**
* **Technical Architecture, Spatial Corridor Clustering & Engineering:** **Antigravity AI**

*(Map cartography © Waze)*

---

## 🚦 What's New in v3.0 — *"The Cutting-Chai & Midnight Curfew Edition"*

* **2-Hour Digest Pace (10m × 12 Fetches, ≥3 Repeats):** Replaced rapid-fire 30-minute pings with a civilized 2-hour digest. Road dramas that vanish faster than a green light at Silk Board don't make the cut—an incident must appear at least **3 times** across 12 fetches *and* still be standing at dispatch time.
* **Strict 22:00–07:00 IST Night Curfew:** Phones sleep peacefully all night unless an Indian city hub crosses **> 250% of its rolling 7-day average** or **15+ night owls** hit thumbs-up on a genuine midnight highway plot twist. Routine 3 AM cones are quietly retired without causing a 7 AM traffic pile-up.
* **Weekly (7d) & Monthly (30d) Snooze Buttons:** Pause either *Telegram Only* or *Everything* via a 1-word variable at the top of `waze_alert_bot.py` (`ALERT_PAUSE_MODE`) or a 1-click dropdown in GitHub Actions—complete with automatic wake-up when the timer expires.
* **Backstage Cables Hidden:** Stripped all internal segment counts, fetch counters, and `[...]` debug brackets from both the public webpage and Telegram posts, rolled minor city potholes into single-line city map links, and added the **Chai-o-Meter** Desi road pulse.
* **Bookmark & Pin Your City:** Shareable URLs (`?hub=Bengaluru`, `?region=West+India`) and a **⭐ Pin Home City** shortcut let commuters bookmark their exact city view.

---

## ⏸️ How to Pause or Resume Alerts Anytime

### Option A — 1-Click in GitHub Actions (No Code Edits)
1. Go to **Actions → India Traffic Digest → Run workflow**.
2. Choose one of:
   * `pause_telegram_1_week` or `pause_telegram_1_month` *(map keeps updating; Telegram snoozes)*
   * `pause_everything_1_week` or `pause_everything_1_month` *(pauses both fetches & Telegram)*
   * `resume_alerts_now` *(wakes everything back up immediately)*

### Option B — Top of `waze_alert_bot.py`
Edit lines 36–37 of `waze_alert_bot.py`:
```python
ALERT_PAUSE_MODE = "PAUSE_WEEK"   # "ACTIVE" | "PAUSE_WEEK" | "PAUSE_MONTH" | "PAUSE_FOREVER"
PAUSE_SCOPE = "TELEGRAM_ONLY"     # "TELEGRAM_ONLY" | "EVERYTHING"
```
Both `"PAUSE_WEEK"` (7 days) and `"PAUSE_MONTH"` (30 days) resume automatically once their timer finishes.
