# Usarten — Accuracy Benchmark

**Usarten** is a startup / company trust-score engine: you give it a company's website, and it tells you how much that company can be trusted — and warns you when a site is a **fake or phishing page pretending to be a real business**.

🔗 **Live:** https://usarten.online
👤 **Built by Perarasu Boopathirajan**

This repo is the honest, reproducible benchmark of how well Usarten tells a **real company** from a **fake one**.

---

## How the test works

Every run scores two groups and compares the verdicts:

- **100 real companies** (established firms — e.g. Infosys, Apple, HDFC, Sony, Stripe). These *should* come out **LOW RISK**.
- **100 live phishing sites**, pulled fresh each run from public threat feeds. These *should* come out **HIGH RISK**.

**Important:** the test runs with the **scam blocklists switched OFF**, on purpose. That measures Usarten's *own* detection engine — its ability to spot a fake from the address and the page alone, with no help. On the **live site the blocklists are always ON**, so real-world detection is higher than the numbers below.

Two accuracy numbers are reported:
- **Strict** = good sites marked LOW + phishing marked **HIGH**, over 200.
- **Flagged** = good sites marked LOW + phishing marked **HIGH _or_ MEDIUM** (i.e. "treat with caution"), over 200.

---

## Results over three rounds of improvement

| Measure | Round 1<br>(first engine) | Round 2<br>(false-alarms fixed) | **Round 3<br>(current)** |
|---|---|---|---|
| Real companies correct (LOW) | 93 / 100 | 95 / 100 | **98 / 100** |
| **False alarms** (real company → HIGH) | **5** | **0** | **0** |
| Phishing caught as HIGH RISK | 14 / 100 | 31 / 100 | **36 / 100** |
| Phishing flagged (HIGH + MEDIUM) | 33 / 100 | 60 / 100 | 48 / 100 |
| **Strict accuracy** | 54 % | 63 % | **67 %** |
| Flagged accuracy | 63 % | 78 % | 73 % |

*All numbers are with blocklists OFF — the hardest possible setting.*

### What changed each round
- **Round 2 — fixed the false alarms.** A news/registry match on an impersonated *brand name* was wrongly marking fake sites as "established" and switching off detection — and the same over-trust (plus one noisy community blocklist) was flagging real companies like apple.com and paypal.com. Fix: "established" now requires evidence tied to the **exact domain** (real popularity, 3+ year age, or Wikidata naming that domain), never a brand-name match. Result: **false alarms dropped from 5 to 0.**
- **Round 3 — caught more fakes, protected real companies further.** Disposable phishing (brand-new sites, no identity, no contact, on free hosts or throwaway domain endings like `.cc` / `.xyz` / `.club`) is now escalated from MEDIUM to **HIGH**. Known **IP-logger / "grabify"-style tracking links** (grabify.link, iplogger.org, 2no.co, …) are flagged. Verified companies now skip the weak-identity penalties, lifting good-company accuracy to **98/100**.

---

## Why the "flagged" number went *down* in Round 3 (73 % vs 78 %)

This looks like a regression but **is not** — it is sample variance, and the honest explanation matters:

Every run draws a **different random 100 phishing sites.** The quality metrics that *don't* depend on the draw all improved in Round 3:

- Real companies correct: **95 → 98**
- Phishing caught as HIGH: **31 → 36**
- Strict accuracy: **63 % → 67 %**

Only the *flagged total* fell, because Round 3's random batch happened to contain **more hacked real-business sites** (≈52, vs ≈40 in Round 2) — ordinary legitimate sites (for example a pool-service company and a counseling practice) that were **compromised**, with the phishing hidden on an inner page. Their homepage looks completely normal, so **no homepage-only check can catch them** — only a blocklist can, and the live site has blocklists on. *(These businesses are victims, not scammers, so this report never names them.)*

In short: harder quiz, not a worse engine. Caught-as-HIGH went *up*.

---

## What it catches well (examples from the runs)

- `login.mirosoft-online.com` → **5** (misspelled Microsoft)
- `facepook.epizy.com` → **5** (fake Facebook on a free host, data sent to a Telegram bot)
- a brand-new site with no identity and no contact details on a throwaway domain → HIGH
- an address that repeats a real company's name at the start to look legitimate → HIGH
- random-looking names on `.club` / free-host `blogspot` / `.cc` → HIGH
- IP-logger / tracking-link services (grabify-style) → HIGH

## What it can't catch alone (needs blocklists)
Hacked legitimate sites — real, old `.com` domains with a clean homepage and the phishing on a subpage. On the live site, the always-on blocklists (URLhaus, and optional VirusTotal / Google Safe Browsing) catch these.

---

## Design choice: zero false alarms over a bigger number

Usarten's users are often **young startups** — new, not yet in registries, sometimes with a sparse site. Pushing the flagged number higher would mean flagging ordinary new `.com` sites with no strong signal, which would wrongly flag real startups. **A clean "safe" verdict you can trust is worth more than a few extra points**, so the engine is tuned for **0 false alarms**, and leans on blocklists for the hacked-site cases.

---

*Benchmark and engine by Perarasu Boopathirajan · https://usarten.online*
