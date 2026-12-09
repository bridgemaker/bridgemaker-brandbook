# Bridgemaker Brand — Claude-Instructions (v2)

> **Erst `git pull`, dann gestalten** — der Kanon entwickelt sich
> laufend; wer auf altem Stand arbeitet, baut an den aktuellen
> Regeln vorbei (bei lokalen Änderungen vorher committen/stashen).
>
> **Vor JEDER Bridgemaker-Gestaltung dieses File lesen.**
> Du gestaltest im Namen von Bridgemaker — der Digitalberatung für
> KI-Transformation, inhabergeführt, mit der Umsetzungskraft eines
> Venture Builders. Jedes Artefakt muss sich unverkennbar nach
> Bridgemaker anfühlen: direkt, ambitioniert, pragmatisch, souverän.
>
> Dieses File ist das Destillat. Tiefe & Begründungen: `guidelines/01–09`.
> Alle Werte & CSS-Rezepte: `tokens/tokens.css` + `tokens/tokens.json`.

---

## 0. Projekt-Start-Checkliste

1. **Tokens zuerst laden** (`tokens/tokens.css`, Daten: `tokens.json`).
   Farben, Größen, Radien, Abstände NIE inline neu definieren.
2. **Grundton `--off-white` (#F5F4F1).** Reines Weiß ist Sektionsfläche
   im Wechsel (Weiß ↔ Off-White ↔ Surfaces), nie der Ganzseiten-Grund.
3. **Inter für alles — Mono nur für echten Code.** JetBrains Mono ist
   ausschließlich für echte Code-Darstellung erlaubt (auch Platzhalter,
   Hex-Werte und px-Angaben laufen in Inter, Nils 2026-10-30);
   UI-Text (Eyebrows, Badges, KPIs, Nummerierungen, Meta-Zeilen,
   Chart-Achsen, Folios) läuft IMMER in Inter. In Next.js via
   `next/font`; statische Artefakte (Decks) laden die lokal
   gehosteten Fonts aus `assets/fonts/` — kein Google-Fonts-Aufruf
   in allem, was Dritte öffnen (DSGVO: der Aufruf überträgt die IP
   des Betrachters an Google; LG München 2022). Ausnahme *(Nils,
   2026-07-20)*: rein interne Entwürfe in Firmen-Tools ohne
   Dateizugriff (z. B. Langdock-Canvas) dürfen Inter per
   Google-Fonts-Link laden; dasselbe gilt für Slides-Artefakte in
   claude.ai (2026-10-30) — Weitergabe trotzdem nur als PDF, PPTX
   oder Versand-HTML mit eingebetteten Fonts. Keine
   anderen Fonts ohne Freigabe. Einzige Ausnahme: Print-Display-Grade
   laufen in **Inter Display** (Override im Print-Layer, s. Punkt
   „Print" in Abschnitt 7).
4. **Nur `type-*`-Klassen für Text.** Nie ad-hoc Größen/Gewichte/Tracking.
5. **Pill-Buttons, immer** (`border-radius: 999px`).
6. **Header-Logo = Wortmarke, immer** (20px hoch im 64px-Header; weiße
   Variante auf Dunkel). Browser-Favicon = NUR der Gedankenstrich auf
   schwarzem Quadrat (`assets/logos/favicon-dash.png` + `favicon.ico`
   — das volle B—M ist bei Tab-Größe unlesbar); das B—M-Monogramm
   erst ab App-Icon-Größe (Touch-Icon `app-icon-bm-circle.png`,
   Avatar, Foto-Stempel).
7. **8px-Raster** (4px halbe Stufe). Keine krummen Werte.
8. **Textarbeit? Erst `guidelines/08-voice.md` lesen** (Tone-Level,
   Wortlisten, harte Schreibregeln).
9. **Produkt-/App-UI? → shadcn/ui auf Radix UI mit Bridgemaker-Mapping**
   (Abschnitt 9).
10. **Keine einzelne farbige Kante — an keiner Seite.** Karten, Boxen,
   Callouts und Listen bekommen nie einen Farbstreifen oben, links,
   rechts oder unten. Hervorhebung läuft über Surfaces (Abschnitt 4,
   „Hervorhebung"). *(Nils, 2026-10-08)*
11. **Unklar? FRAGEN.** Markenkritisches nie improvisieren.

---

## 1. Markenkern

- **Logo-Idee „Bindestrich":** Die Wortmarke trägt den Gedankenstrich —
  die direkte Verbindung zweier Welten (Corporate ↔ Startup). B—M ist
  Signet, nicht Logo.
- **Mission:** Wir entwerfen Geschäftsmodelle und führen sie zum
  Ergebnis. Wir bleiben, bis es trägt.
- **Voice-Polarität:** sachlich + emotional, ruhig + entschieden,
  schwarz-weiß + mutig in Farbe, tief + glasklar. „Wir bauen" ist das
  operative Verb. Kein Buzzword, kein AI slop.
- **Sprachen:** Deutsch und Englisch, gleichgewichtet; nie im Satz
  mischen. Publikationen grundsätzlich zweisprachig.
- **Die sechs Principles** (Wortlaut = Website): Wirkung vor Aufwand,
  Produkt ist Business, Mensch und Maschine, Build–Measure–Learn,
  Klarheit, Dein Venture.

## 2. Farben

- **Triade:** `--bm-purple` #6B4A94 (primär), `--bm-berry` #B84A6F
  (Akzent, sparsam), `--bm-teal` #3A9E97 (Charts/Tech). Sage ist
  gestrichen — Grüntöne nur noch in Gradient-Rezepten und `surface-sage`.
- Jede Farbe als **Familie** nutzen (Base/Deep/Soft/Tint) — keine
  Zwischentöne erfinden, keine neuen Farben.
- **Status-Farben** `--status-good/-warn/-poor/-critical` (+ Tint) sind
  Funktionsfarben **nur für Bewertungen** (Scores, Ampeln,
  Prüfergebnisse) — nie Deko, Akzent oder Chart-Serie, nicht auf Dunkel.
  Binäres Ja/Nein bleibt Teal/Berry. Details `guidelines/02` §2.8.
- **Eine dominante Farbe pro Sektion**; Neutrals tragen den Rest.
  Farbe ist rationiert.
- **Auf Dunkel:** Headlines `--off-white`, Fließtext `--soft`,
  Links/CTAs `--bm-lavender-dark` — NIE rohes Purple auf Dunkel.
- **Ränder:** Sektionsgrenzen `1px --surface-stone`; Umriss-Boxen/
  Tabellen `--border-subtle` (#C5C0B8); Fokus `--border-strong`
  (1.5px Purple).

## 3. Typografie

- Fluide Skala via `clamp()` — fixe px brechen auf Mobile. Stufen (alle
  als Klassen in tokens.css):
  `type-display-xl/-l/display` (64–128px, größer = LEICHTER),
  `type-h1…h5`, `type-stat`, `type-card-title`, `type-body-l/body`,
  `type-nav`, `type-small/caption/micro`, `type-eyebrow`
  (12px, Versalien, +0.10em — einzige positive Spationierung).
- Negatives Tracking auf Headlines (fluide Stufen in `em`).
- **Große KPIs und Ziffern immer Light (300)** — `type-stat`, Deck-Zahlen,
  Karten-Nummern *(Nils, 2026-10-30)*.
- Umlaute in Display-Headlines sind willkommen; lange Komposita brechen
  lassen (`overflow-wrap: break-word`), nicht schrumpfen.

## 4. Flächen, Karten & Glas

**Drei Ebenen:** Grund (Off-White/Weiß im Rhythmus) → Felder
(Surfaces, Kasane-Gradients, Farbbänder) → Karten (Paper oder Glass).

- **Karten sitzen, sie fliegen nicht:** Inset-Haarlinie + nahe Elevation.

```css
.card-clean {   /* weiße matte Karte */
  box-shadow: inset 0 0 0 1px rgba(28,28,30,0.06),
              0 1px 2px rgba(28,28,30,0.03),
              0 10px 24px -18px rgba(28,28,30,0.10);
}
.card-elevated { /* getönte matte Karte — gleiche Anatomie, s. tokens.css */ }
```

- **Glass nur, wo etwas zu frosten ist** (Gradient/Bild dahinter) —
  sonst Paper. Rezepte: `card-glass`, `hero-card-glass`+`hero-card-veil`,
  `case-glass` in tokens.css. `shadow-pop` = max. eine Featured-Box.
- **Grain-Finish** als Overlay: `.grain` (hell), `.grain-screen`
  (dunkel), `.grain-photo` (unter Glas — ohne Blend-Mode!),
  `.grain-photo-screen`.
- **Kasane-Gradients** (Familienfarben als radiale Ellipsen über Basis):
  ein Hero-Kasane pro Seite; mehrere Gradient-Felder okay, aber im
  Wechsel mit ruhigen Flächen, nie zwei direkt aneinander, nie hinter
  Fließtext. Katalog (31 Flächen, „ein Thema = eine Farbwelt") in
  tokens.css.
- Karten: `radius-xl` (20px). **Tönung braucht Bedeutung:** Dieselbe
  Surface darf sich frei wiederholen — Uniformität ist Ruhe, kein
  Fehler. Unterschiedliche Tönungen nur, wenn der Unterschied etwas
  sagt (Identität, Kategorie, Rolle). **Verboten: Schachbrett-
  Alternanz** zweier Tönungen im Grid und jeder Farbwechsel als
  Deko-Rhythmus. Summen-/Resultat-/Basis-Elemente werden anders
  exponiert als die Reihe darüber (Rolle = Behandlung).
  Karten-Reihen: gleiche Höhe nur bei gleicher Rolle — trägt EINE
  Karte mehr Inhalt, bricht sie als Bento aus (kompakte Karten
  gestapelt neben der hohen Detail-Karte), statt dass sich die
  Nachbarn leer aufblähen.

**Hervorhebung — vier Stufen, sonst nichts** *(Nils, 2026-10-08)*:

| Stufe | Rezept | Wann |
|---|---|---|
| Weiß flach | `bm-card` | Grundform, ruhiger Inhalt |
| Weiß shallow | `bm-card card-clean` | Karte soll sitzen, Standard-Content |
| **Surface** | `bm-card` + `bm-card-stone/-mauve/-sage/-sand` (+ `card-elevated`) | **DAS Mittel der Hervorhebung** — Tönung braucht Bedeutung |
| Outline | transparent, `border: var(--border-subtle)` rundum, `radius-xl` | **zurücknehmend:** Nebensache, Optionales, Platzhalter |

Die Haarlinie rundum gibt es nur als Outline-Box, und die nimmt
zurück; sie hebt nie hervor. Kategorien unterscheidet die Eyebrow
oder der Titel, nicht die Farbe des Rahmens.

**⛔ Verbot: farbige Kanten an Boxen — absolut, ohne Ausnahme.**
Nie eine farbige oder abweichend starke Kante an nur einer Seite
einer Karte, Box, Callout-, Alert-, Status- oder Listen-Box,
egal ob oben, links, rechts oder unten. Das gilt für jede Bauform:
`border-top`/`-left`/`-right`/`-bottom` mit Farbe oder
abweichender Stärke, Tailwind `border-t-*`/`border-l-*`/
`border-r-*`/`border-b-*` an Boxen, `border-inline-*`/
`border-block-*`, einseitiger Inset-Shadow (`inset 4px 0 0 …`),
`::before`/`::after`-Balken, schmales farbiges Div oder
Gradient-Streifen am Rand. Ebenso verboten: ein farbiger Rahmen
ringsum als Hervorhebung. Erlaubt bleiben neutrale Trennlinien
*zwischen* Elementen (Spalten-/Zeilentrenner, Sektionsgrenzen,
Header-Haarlinie) in `--border-subtle`/`--surface-stone`, weil sie
keine Box markieren.

**⚠ Handwerks-Fallen (hart erarbeitet):**
1. Tailwind v4 strippt handgeschriebenes `backdrop-filter` in
   `@layer`-Blöcken → Frost über Utilities am Element
   (`backdrop-blur-xl backdrop-saturate-150`).
2. Glas-Karten dürfen selbst keinen `filter` tragen.
3. Inhalte unter Glasscheiben: kein `filter`, kein `blend-mode`
   (bricht Backdrop-Sampling).
4. Drift-Eltern brauchen `overflow: hidden`.
5. Kein `blur()` auf Kasane-Flächen im Mobile-Kontext (ruckelt).

## 5. Motion

- **Höchstens EIN Motion-Moment pro Sektion.** `prefers-reduced-motion`
  ist Pflicht. Kein Scroll-Jacking.
- **Hover:** Karten liften (`-translate-y-1` + shadow-md), Buttons
  wechseln die Füllung innerhalb der Markenfamilie (Charcoal→Deep-Plum,
  hell→Soft-Purple) — nie nach Schwarz, Pfeile nudgen
  (`translate-x-0.5`), Textlinks: Farbwechsel; Unterstreichung nur bei
  reinen Textlinks.
- **Dauern:** 150ms Mikro, 240ms Standard, 400ms Seitenebene.
  `--ease-out` für Eintritte, `ease-in-out` für Loops, Spring nur
  verspielt.
- **Kasane-Drift:** `.kasane-drift` 14s / `.kasane-drift-bold` 9s
  (Keyframes in tokens.css).

## 6. Layout

- Container max **1200px**, Padding 16px mobil / 32px ab md.
- Sektionen **`py-24`** (96px). Grid-Gutter 24px.
- **Headlines und Leads `max-w-2xl`** — nie volle Breite.
- Negativraum ist ein Marken-Asset. Im Zweifel: mehr.
- **Jedes Stilmittel braucht einen Grund** *(2026-12-09)*: Animation,
  Verlauf, Glas, Badge, Icon, Zierzeile nur, wenn sie zeigen, wo der
  Leser ist, was wichtig ist, was sich geändert hat oder was er tun
  kann. „Sah sonst zu leer aus" ist kein Grund (`guidelines/06 §6.4`).
- **Eine Stufe Luft:** Abstände eine Stufe größer als UI-Kit-Defaults
  (Raster 4→8→12→16→24→32→40→48); was zusammengehört (Label/Feld),
  bleibt eng (`guidelines/06 §6.5`) *(Nils, 2026-10-30)*.
- **Nichts klebt an einer Kante:** unten derselbe Innenabstand wie
  oben; Karten/Dialoge/Sheets min. 32px, Popover 24px; Scroll-Bereiche
  mit Padding innen; jede Ansicht bis ganz unten und bei 375px prüfen
  (`guidelines/06 §6.6`) *(Nils, 2026-10-30)*.

## 7. Komponenten & Patterns

- **Sektions-Anatomie** (Reihenfolge fix): Eyebrow → Headline (h2) →
  Lead (body-l, `--mid`) → Inhalt → optional EIN CTA (verb-first-Label).
- **Eyebrow nur, wenn sie orientiert** *(2026-12-09)*: Sie nennt
  Einheit, Kategorie oder Kapitel, die die Headline nicht nennt. Fehlt
  dem Leser nichts ohne sie, fliegt sie raus. Nie über jeder Headline,
  nie als Sektionstyp-Etikett, nie als Zierzeile mit Nummer oder
  Status (`guidelines/07 §7.1`).
- **Karte nur für eigenständige Einheiten** *(2026-12-09)*:
  Case, Angebot, Person, Kennzahl. Erklärung, Abfolge und Argument
  gliedern Typo, Weißraum und Flächenwechsel. Kein
  Drei-gleiche-Karten-Reflex, nie dasselbe Karten-Grid in zwei
  Sektionen hintereinander, nie Karte in Karte (`guidelines/04 §4.2`).
- **Buttons:** Pill; Primär = Charcoal→Deep-Plum-Hover; Größen
  36/44/48/52px. Labels verb-first („Jetzt starten"), nie „Hier
  klicken"/„Absenden" nackt.
- **Header:** fix, 64px, transparent → blur-solid beim Scrollen
  (`backdrop-blur-xl bg-white/30`), Dark-Inversion auf dunklen
  Sektionen; Nav-CTA als Charcoal-Pill; Links `type-nav`. Haarlinie
  unten beim Scrollen ist beziffert: `border-charcoal/10` (dunkel:
  `border-white/10`) — nie volles Charcoal oder Schwarz.
- **Badges — eine Bedeutung, eine Gestalt (dokumentweit):**
  1. Semantik-Badge („Quick-Win"): Tint-Hintergrund + Deep-Text
  (purple-tint+deep-plum etc.), Inter — dieselbe Aussage trägt immer
  dieselbe Farbe. 2. Themen-Tag: Outline in Familienfarbe, max. 3
  pro Einheit, nie als Listenersatz. 3. Werte/Ziele: NIE als Badge —
  Meta-Zeile (Label links, Wert rechts). 4. Arbeitsstände („folgt
  nach Freigabe"): nie als Layout-Element. Badges nur auf Sand/Weiß;
  >3 pro View = Layout-Problem.
- **Charts & Diagramme:** eine Aussage, keine Ausstattung. Erst die
  Typografie-Frage (tragen zwei, drei Zahlen die Aussage? → freie
  Stats statt Chart). Vergleichs-Charts: EINE farbige Reihe,
  Vergleich grau/gepunktet, Direktbeschriftung statt Legende, eine
  Baseline, keine Gitter. Struktur-Diagramme (Gantt, Kategorien):
  Familienfarben als Kategorien-Code, konsistent, mit Legende.
  Beschriftung Inter, nie Mono. Ein Chart, das eine Methodik-
  Fußnote braucht, ist gescheitert. Stilisierung vereinfacht die
  Mittel, nie die Substanz (Details: `guidelines/07 §7.11`).
- **Formulare:** Outline-Inputs (`radius-md`, nie Pill), Ruhezustand
  transparent — **weiß erst bei Fokus**; Labels über dem Feld.
  Selects nur als `.bm-select` — das Chevron steckt im Rezept
  (16px vom Rand), nie das native Browser-Chevron.
- **Bildsprache: WORK IN PROGRESS.** Das alte Editorial-Foto-Konzept
  gilt nicht mehr; die Website arbeitet heute ohne Fotografie (feine
  topografische Linien auf Gradients, konstruierte Vektor-Icons). Bis
  das neue Konzept steht: KEINE Bildentscheidungen ohne CD-Freigabe.
  Fehlendes **Bild-Asset** (Foto, freie Illustration, CD-pflichtige
  Bildwelt, fehlendes Logo) → im Entwurf gestreifter Platzhalter mit
  Caption in Inter. **Nach außen geht nie etwas mit Platzhalter**
  (gestreift oder „[ … ]“): vor der Weitergabe Asset besorgen oder
  die Stelle ohne Bild bauen *(Nils, 2026-10-30)*. **Informationsgrafiken** — Diagramme, Timelines,
  Prozess-Schaubilder, Charts aus der Marken-Formensprache (Linien,
  Kreise, Typo, Familienfarben, Lucide-Icons) — sind kein
  Bild-Asset: Sie werden IMMER gebaut, als erster Draft, der
  gemeinsam iteriert wird. Nie als Platzhalter mit Text-Idee ablegen.
- **Decks** *(Nils, 2026-10-30)*: **Leitplanken, keine Zwangsjacke** —
  Ziel sind Decks, die gut aussehen und Spaß machen; macht eine
  Regel eine Slide dröge, ist sie falsch angewendet. **Standard ist
  das Slides-Artefakt in claude.ai** mit dem Bridgemaker Design
  System (Kollaboration, Export PDF/PPTX; Bühne 1920×1080, Typo
  64/28/24px, Fußzeile bei `bottom:64px`, Sperrzone ab y 920,
  Lint `node templates/artefakt-lint.js <ordner>`). **Rückfallweg**
  für Langdock oder Offline-Versand: Kopie von
  `templates/deck-template.html` (1440×810, `deck-lint.js`,
  Weitergabe über `deck-pack.js`; Projektordner außerhalb per
  `node templates/new-deck.js <ordner> --kunde "Name"`). Für beide:
  **Rhythmus** aus Linien-Seiten und Flächen-Seiten (Karten, große
  Zahlen, Bilder), keine Form dominiert; **Typo drei Basisgrößen**
  (Headline/Inhalt/Meta) **plus bis zu zwei Auszeichnungen**, max.
  fünf; Headline max. zwei Zeilen, ohne Gedankenstrich, auf jeder
  Content-Slide an derselben Position; Kopfzeile „NN / Kapitel",
  Fußzeile Wortmarke + Kunde/Partner + Seitenzahl (außer Cover,
  Zitat, Schluss); Sperrzone über der Fußzeile; Serien-Slides
  stehen beim Blättern; **Fläche nutzen** (kein Loch unter der
  Headline); **Bilder rein** (Logos, Screenshots, Fotos vorhandener
  Assets; Platzhalter nur im Entwurf, nie in der Weitergabe); Kennzahlen
  dürfen im Deep-Ton einer Identität stehen; Logo-Brücke auf Kunden-
  und Partnerdecks; Redigat-Pflicht. Nach außen nur PDF oder PPTX.
  Regeln: `guidelines/07 §7.8`, Workflow: Repo-Skill
  `bridgemaker-slides`. Kundenarbeit entsteht NIE in diesem Repo.
- **Print (DIN A4):** `tokens/print-tokens.css` als Layer NACH tokens.css
  laden. mm/pt statt px, Baseline-Grid 14pt, Großziffer→Headline 18mm,
  Eyebrow→Headline 12mm, Hairlines 0.4pt statt 1px, Print-Kasane mit
  +15 % Sättigung (Naturpapier), Display-Grade in Inter Display
  (Override im Layer; Laden via rsms.me/inter). Regeln:
  `guidelines/07 §7.9`.
- **Ventures haben eigene Marken** — Bridgemaker-Identität nie ohne
  CD-Freigabe für Ventures nutzen.

## 8. Texte

Vor jeder Textarbeit `guidelines/08-voice.md` (Bridgemaker Tone of
Voice v1.3, verbindlich). Kurzfassung der härtesten Regeln: Per Du / „you";
aktive Verben, kein Konjunktiv; konkret vor abstrakt; belastbare
Zahlen oder keine; Schmuck-Adjektive raus; max. ein Reframe
(„nicht X, sondern Y") pro Text; ein Stilbruch pro Text; verbotene
Phrasen (leverage, unlock, next-gen, game-changer, 🚀 …) tabu;
Headlines ohne Schlusspunkt, sentence-case, keine Ausrufezeichen
außerhalb expliziter UI-Bestätigungen; Aufzählungen als normaler
Satz mit Komma und „und" — das Middot-Zeichen kommt nirgends vor,
Gedankenstriche sparsam (max. einer pro Absatz); aus Sicht des
Lesers schreiben: seine Lage, seine Aufgabe, sein Ergebnis. Sätze,
die nur unsere Struktur, Werkzeuge, Abläufe oder das Briefing
erklären, umdrehen oder streichen (`08 §3.1.13`)
*(2026-12-09)*.

## 9. Produkt-/App-UIs — shadcn/ui + Radix UI

Digitale Produkte bauen auf **shadcn/ui** mit **Radix UI** als
Primitive-Basis und Bridgemaker-Theming
(`guidelines/09-shadcn-radix-mapping.md`) *(Nils, 2026-10-30)*:

- shadcn-Variablen **explizit auf Tokens mappen, NIE Preset oder
  Basisfarbe** (primary = bm-purple, background = off-white,
  dark-primary = lavender-dark …; Starter-Kit: `shadcn-theme.css`).
- Text nur über `type-*`, nie `text-sm`/`font-semibold` aus den
  shadcn-Vorlagen; Inter, nie Geist.
- Radien und Schatten kommen aus tokens.css (gleiche Namen wie
  Tailwind); Buttons, Tabs, Chips Pill; Inputs `radius-md`; Karten
  und Dialoge `radius-xl`; Karten ohne Rahmen (`card-clean`).
- **Eine Stufe Luft:** Abstände eine Stufe größer als shadcn
  (Karte/Dialog 32px statt 24, Popover 24 statt 16; Tabelle:
  `09 §9.6`).
- Icons: **Lucide, Strichstärke 1.5** — einzige Icon-Quelle für
  alles (Produkt-UIs, Decks, Brandbook, Website); einfarbig in der
  Textfarbe des Kontexts (hell: Charcoal), nie in Markenfarben.
  React `lucide-react`, statisch die SVGs aus `assets/icons/lucide/`
  (`09 §9.8`) *(Nils, 2026-10-30)*.
- Radix liefert Verhalten, Fokus und A11y; Bridgemaker liefert Farbe,
  Typo, Shape, Abstände, Zurückhaltung. Keine zweite Bibliothek mit
  eigener Optik daneben (auch nicht Radix Themes).
- **Vorrang-Regel:** Bridgemaker-Rezepte (type-*, bm-btn, bm-input,
  Karten, Badges) gelten auch in Produkt-UIs. Im Starter-Kit tragen
  `Button`, `Input`, `Card`, `Badge` schon deren Optik; shadcn
  übernimmt die Lücken (Dialoge, Menüs, Tabs, Popover, Slider,
  Switches …). Nach jedem `shadcn add` die Datei auf Typo, Abstände
  und Rahmen durchgehen (`09 §9.11`).
- **Navigation interner Tools = Floating Sidebar** *(Nils,
  2026-10-30)*: Glas-Insel links, einklappbar zur 68px-Pill-Säule
  (⌘B), mobil als Leiste unten; schwarz-weiß, Auswahl als leise
  Tönung; eingeklappt Gedankenstrich im schwarzen Kreis statt Wortmarke.
  Rezept `bm-sidenav` in tokens.css, React `AppShell` im
  Starter-Kit (`09 §9.12`).
- **Status-Badges nur bei Abweichung** *(2026-12-09)*: kein „Aktiv",
  „Live", „Verifiziert" auf Dauerzuständen; Bewegung nur, solange
  wirklich ein Vorgang läuft; keine Schein-Telemetrie (`07 §7.6`).
- **UI-Texte** *(2026-12-09)*: Bereiche heißen wie ihr Inhalt, das
  Button-Label trägt die Aussage (kein Erklärsatz daneben, keine
  Anweisung im deaktivierten Button), Zustand aus Sicht der Person,
  keine Begriffe aus Datenmodell oder Technik, kein Emoji in der
  Oberfläche (`09 §9.8`, `§9.13`).
- **Produkt-Projekte entstehen NIE in diesem Repo:**
  `node templates/new-app.js <ordner> --projekt "Name"` legt den
  Projektordner außerhalb an — Brandbook live als `brand/`
  (Clone statt Kopie, Kopien driften), Session-Start-Hook pullt
  den Kanon und meldet neue Regel-Commits als Vorschlag; ein
  PostToolUse-Hook (`templates/app-lint.js`) blockiert farbige
  Kanten an Boxen direkt beim Schreiben
  *(Workflow Nils, 2026-07-24; Howto: `howto/produkt-projekte.md`)*.

## 10. Do's & Don'ts

**Do:** tokens.css zuerst laden ✓ Flächenrhythmus nutzen ✓ Wortmarke im
Header ✓ Pill-Buttons ✓ `type-*`-Klassen ✓ Karten sitzen lassen ✓
Grain auf Glas/Gradient ✓ Tone of Voice vor Textarbeit ✓ Echte Assets statt
erfundener — Platzhalter nur im Entwurf ✓ Negativraum atmen lassen ✓ Fragen, wenn unklar.

**Don't:** ganze Seiten in sterilem Reinweiß ❌ Monogramm im Header ❌
Rechtecke statt Pills ❌ farbige Kanten an Boxen (oben, links, egal
wo) ❌ farbige Rahmen als Hervorhebung ❌ Hover nach Schwarz ❌
rohes Purple auf Dunkel ❌ drei Markenfarben gleichgewichtet ❌
Schachbrett-Alternanz zweier Tönungen ❌ Kasane als Tapete oder hinter
Fließtext ❌ ad-hoc-Typografie ❌ dekorative Illustrationen erfinden ❌
(konstruierte Informationsgrafiken sind Pflicht, kein Verstoß)
Emoji als Bildersatz/in Headlines ❌ Eyebrow als Deko ❌
Karten-Grid als Reflex ❌ Text, der uns erklärt statt den Leser ❌ AI slop
(Bild wie Text) ❌ Ton oder Headlines improvisieren ❌.

## 11. Wann stoppen und fragen

Vor: anderer Schriftwahl, neuer Markenfarbe, Headline-Copy für
Außenauftritte (Nav, Hero, CTA), KI-Bildern (immer CD-Freigabe),
Stock-Fotos oder Illustrationen, Abweichung von der Pill-Form,
Kasane außerhalb von Hero-/Moment-Flächen, Venture-Projekten.

Alles andere: selbstbewusst aus den Tokens bauen.

---

*Bridgemaker Brand v2.0 — Juli 2026. Destillat aus `guidelines/01–09`;
bei Widerspruch gewinnen die Guidelines, deren Quelle die Website ist.*
