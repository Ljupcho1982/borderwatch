# 🛂 BorderWatch

**Arrival-risk screening for airports, airlines & border crossings.**

Enter a passenger's **country of origin** and get an instant one-screen risk dossier — an overall
risk band, five sub-scores, and a recommended-action checklist.

![BorderWatch demo](borderwatch-demo.gif)

## ⬇️ Download

**[Download the latest Android APK »](../../releases/latest/download/BorderWatch-debug.apk)**

Then open the file on your Android device and allow *Install from unknown sources* if prompted.
(~3.7 MB · debug build for testing.)

## Five risk categories
| | Category | Signals | Border relevance |
|---|---|---|---|
| 🦠 | **Human disease** (incl. epidemics) | mpox, cholera, dengue, measles, polio | health screening |
| 🐄 | **Animal disease** | FMD, African swine fever, avian influenza | import restrictions, veterinary checks |
| ⚔️ | **Conflict / war** | armed conflict, displacement | identity checks |
| 🌊 | **Natural disaster** | floods, cyclones, earthquakes, wildfires | document integrity |
| 📋 | **Travel advisory** | government risk levels 1–4 | official guidance |

## Features
- 📊 Per-country **risk dossier** with animated gauge + action checklist
- ⭐ **Watchlist** with local-notification alerts on risk-band changes
- ✈️ **Flight-manifest mode** — add every passenger-origin country → one aggregated screening summary
- 🚨 **Loud emergency alarm** (full-screen, on-screen event data) on disease / disaster escalation
- 🌍 **All 24 official EU languages**, works **offline**
- 🗺️ World risk map

Built as a PWA + Capacitor Android app. Aggregates authoritative public data — **WHO, WOAH/WAHIS,
ReliefWeb (UN OCHA), USGS** — to *assist* screening.

## ⚠️ Disclaimer
Aggregates public data to **assist** screening decisions. **Not** official border, medical, or import
guidance — official rules always govern. Framed around biosecurity and public-health information,
not passenger profiling.
