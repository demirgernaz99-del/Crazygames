# 🏗️ Sky Stack

Ein simples, süchtig machendes One-Tap-Spiel im Stil der Hyper-Casual-Hits auf CrazyGames:
Ein Block gleitet hin und her — tippe im richtigen Moment, um ihn auf dem Turm zu stapeln.
Alles, was übersteht, wird abgeschnitten. Perfekte Treffer geben Combos und Bonuspunkte.
Wie hoch kommst du?

**Das komplette Spiel ist eine einzige Datei: `index.html`.** Keine Abhängigkeiten, keine Assets, kein Build-Schritt.

## Features

- 🎮 Ein-Finger-Steuerung (Touch, Maus, Leertaste) — funktioniert auf Handy und Desktop
- ✨ Combos, Partikel, Screen-Shake, Sound (per WebAudio erzeugt, keine Audiodateien)
- 🏆 Highscore wird lokal gespeichert
- 📺 **CrazyGames SDK v3 bereits integriert** (das ist deine Einnahmequelle):
  - **Interstitial-Werbung** ("midgame") — erscheint bei jedem 3. Neustart, max. alle 90 Sekunden
  - **Rewarded-Werbung** — "Continue"-Button: Werbung schauen → Turm behalten und weiterspielen
  - `happytime()`, `gameplayStart/Stop()`, Lade-Events — alles, was die CrazyGames-QA sehen will
- 🛡️ Läuft auch ohne SDK bzw. mit Adblocker fehlerfrei weiter (QA-Anforderung)

## Lokal testen

```bash
cd Crazygames
python3 -m http.server 8000
# dann im Browser: http://localhost:8000
```

Oder einfach `index.html` doppelklicken — das Spiel läuft auch direkt aus dem Dateisystem.

## 💰 So verdienst du damit Geld auf CrazyGames

CrazyGames zahlt Entwickler über ein **Umsatzbeteiligungsmodell**: Du bekommst einen Anteil
der Werbeeinnahmen, die dein Spiel erzeugt (Interstitials, Rewarded Ads, In-Game-Zeit).
Auszahlung ab einem Mindestbetrag, in der Regel monatlich.

### Schritt für Schritt

1. **Developer-Account anlegen:** <https://developer.crazygames.com> → "Sign up" (kostenlos).
2. **Spiel als ZIP packen:** Die `index.html` muss im Wurzelverzeichnis des ZIPs liegen:
   ```bash
   zip skystack.zip index.html
   ```
3. **Spiel einreichen:** Im Developer-Portal "Submit game" → HTML5-Upload → ZIP hochladen.
   Dazu brauchst du:
   - **Name** (Tipp: benenne es um, damit es einzigartig ist — z. B. "Wolken-Turm", "Stack Frenzy", …)
   - **Beschreibung** (kurz, auf Englisch, mit Keywords wie *stack*, *tower*, *arcade*, *one tap*)
   - **Thumbnail/Cover** (wichtigster Faktor für Klicks! Mach einen bunten Screenshot vom Turm,
     groß und kontrastreich, wenig Text)
   - Kategorie: *Casual* / *Arcade*
4. **QA abwarten:** CrazyGames prüft jedes Spiel manuell (einige Tage). Die technischen
   Anforderungen (SDK-Events, Werbung, Adblock-Verhalten, Mobile-Tauglichkeit) erfüllt dieses
   Spiel bereits.
5. **Veröffentlichen & verdienen:** Nach Freigabe erscheint das Spiel auf crazygames.com und du
   siehst Aufrufe + Einnahmen im Developer-Dashboard.

### Realistische Erwartungen

- Die Einnahmen hängen fast nur von der **Spielerzahl** ab. Ein einzelnes simples Spiel bringt
  anfangs meist kleine Beträge; Entwickler mit mehreren Spielen und guten Thumbnails skalieren das.
- Die ersten Tage nach Veröffentlichung pusht CrazyGames neue Spiele — ein gutes Thumbnail und
  eine kurze, packende Beschreibung entscheiden, ob Spieler hängenbleiben.
- **Iteriere:** Schau im Dashboard auf die durchschnittliche Spielzeit. Je länger die Sessions,
  desto mehr Werbung, desto mehr Geld.

### Dasselbe Spiel auf weiteren Plattformen (mehr Reichweite = mehr Geld)

| Plattform | Modell |
|---|---|
| [CrazyGames](https://developer.crazygames.com) | Revenue Share (dieses Spiel ist dafür gebaut) |
| [Poki](https://developers.poki.com) | Revenue Share (eigenes SDK nötig, Umbau ist klein) |
| [GameDistribution](https://gamedistribution.com) | Revenue Share, verteilt an viele Portale |
| [itch.io](https://itch.io) | Spenden/Verkauf, gut für erste Sichtbarkeit |

> ⚠️ Wenn du das Spiel bei anderen Portalen einreichst, entferne vorher das CrazyGames-SDK-Script
> bzw. ersetze es durch das SDK des jeweiligen Portals — die meisten Portale erlauben kein fremdes SDK.

## Technik-Überblick (für Anpassungen)

Alles liegt in `index.html`:

| Stellschraube | Wo | Wirkung |
|---|---|---|
| `moverSpeed()` | `game`-Objekt | Schwierigkeit (Gleitgeschwindigkeit) |
| `PERFECT_TOL` | `onResize()` | Wie tolerant "Perfect" gewertet wird |
| `combo % 4 === 0` | `resolveDrop()` | Wie oft der Block wieder wächst |
| `gameOverCount % 3` | Restart-Handler | Häufigkeit der Interstitial-Werbung |
| `baseHue` / `colorOf()` | `game`-Objekt | Farbschema |
