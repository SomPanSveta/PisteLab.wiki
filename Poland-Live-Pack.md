# Poland Live Pack (`PL`)

PisteLab ships a complete, **100% zero-API-key Poland Live Pack** covering **20 Polish ski resorts (all 20 with live lift, slope & snow status)**, **37 official IMGW-PIB mountain & valley weather stations**, **official TOPR & GOPR EAWS CAAMLv6 avalanche bulletins**, and **36 binary-verified live HTTPS webcams**.

---

## 1. 20 Built-In Polish Ski Resorts (20/20 Live)

| Region | Resorts (All Live) | Feed Source |
| :--- | :--- | :--- |
| **Beskidy** | Szczyrk Mountain Resort, Wisła Nowa Osada, Mosorny Groń (Zawoja) | TMR Live (`szczyrkowski.pl`), PKL, SSR HTML |
| **Podhale & Tatry** | Kotelnica Białczańska, Rusiń-Ski, Jurgów Ski, Czarna Góra Koziniec, Długa Polana, Polana Szymoszkowa, Harenda, Witów-Ski, Suche, Kasprowy Wierch, Palenica | Tatry Super Ski JSON API, PKL |
| **Beskid Sądecki** | Jaworzyna Krynicka, Słotwiny Arena | PKL, SSR HTML |
| **Sudety (Karkonosze & Kłodzko)** | Zieleniec Sport Arena, Czarna Góra Resort, Ski Arena Szrenica, Karpacz Ski Arena | Native SSR HTML |

- Locale `pl-*` automatically prioritizes **`PL`** first in the country filter bar (`All / PL / SK / CZ / AT / IT / SI / HR / DE / CH`).
- All feeds use memory + disk caching with graceful offline stale fallback.

---

## 2. 37 Official IMGW-PIB Mountain & Snow Stations

- Powered by **IMGW-PIB Open Data** (`danepubliczne.imgw.pl`), providing live temperature (`°C`), wind speed & direction, pressure (`hPa`), humidity (`%`), and snow depth (`cm` -> SI `m`) across **Kasprowy Wierch (1,987 m)**, **Śnieżka (1,603 m)**, **Hala Gąsienicowa**, **Zakopane**, **Bielsko-Biała**, **Jelenia Góra**, **Kłodzko**, and surrounding mountain regions.

---

## 3. Official TOPR & GOPR EAWS Avalanche Bulletins

- Daily **EAWS CAAMLv6** avalanche bulletins (danger scale 1–5, elevation bands, avalanche problems, dangerous aspects, and snowpack summary) covering:
  - **TOPR (`PL-12`):** Tatry
  - **GOPR (`PL-01`, `PL-02`, `PL-03`):** Karkonosze, Babia Góra, Bieszczady

---

## 4. 36 Binary-Verified Live Webcams & SOS

- **36 live HTTPS JPEG webcams** across Polish ski slopes and summits.
- **Offline Mountain Rescue SOS:** GPS inside Poland automatically maps to **TOPR / GOPR `985`** (with `112` secondary).
