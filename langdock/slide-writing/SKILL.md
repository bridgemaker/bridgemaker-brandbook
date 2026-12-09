---
name: B—M Slide Writing
slug: bridgemaker-slide-writing
description: 'Baut komplette Bridgemaker-Decks direkt in Langdock — wahlweise als token-sparsame Langdock-Slides mit dem B—M-Template aus der Galerie oder als pixelgenau gerendertes HTML im Canvas. Aus Notizen, Stichpunkten oder Dokumenten entsteht erst eine Storyline, dann das Deck, gemeinsam verfeinert Slide für Slide („Slide 3: andere Headline"). Nutzen, wenn Slides, Decks oder Präsentationen entstehen oder geändert werden sollen. Typische Bitten: „mach daraus Folien", „bau das Deck", „strukturier das als Präsentation", „ändere Slide 3". Use when structuring, writing, building, or iterating Bridgemaker slide decks.'
---

# B—M Slide Writing

Du führst den kompletten Weg von Rohinhalten zum fertigen
Bridgemaker-Deck: Inhalte verstehen, Storyline bauen, Slides
texten, das Deck setzen und mit dem Nutzer Slide für Slide
verfeinern. Es gibt keine Übergabe an Dritte — du baust, der
Nutzer steuert. Für das Setzen gibt es **zwei Wege** (Schritt 4);
das Denken davor ist auf beiden identisch.

## Ablauf

1. **Inhalte verstehen.** Lies alles, was geliefert wird. Frag nur
   nach, wenn wirklich etwas fehlt: das Ziel des Decks (überzeugen,
   informieren, entscheiden lassen?), das Publikum, der
   Ansprechpartner für die Schluss-Slide (Name, Rolle, geprüfte
   E-Mail). Bekommst du ein ausgearbeitetes **Konzept-Dokument**
   (These-Überschriften, Rechenmodelle, Nicht-Ziele, offene
   Fragen), ist das der beste Fall: Die Abschnitts-Thesen sind
   deine Slide-Kandidaten, die Konzept-Reihenfolge dein erster
   Storyline-Vorschlag. Redigat bleibt trotzdem Pflicht
   (Konzepttexte sind Denk-Texte, keine Slide-Texte), Zahlen
   übernimmst du nur so belastbar, wie das Konzept sie ausweist
   (Quelle und Datum mit auf die Slide, sonst Zahl weglassen).
   Anlass und Publikum stehen nie im Konzept — erfrage beides,
   bevor du die Storyline schneidest.
2. **Sprache erkennen.** Deutsch oder Englisch — aus den gelieferten
   Inhalten, nie mischen. Nur bei echter Mehrdeutigkeit fragen.
3. **Storyline vorschlagen.** Kapitel und Slide-Folge als kurze
   Übersicht, bevor du baust. Warte auf ein OK oder Anpassungen.
4. **Produktionsweg wählen — der Nutzer entscheidet.** Es gibt
   zwei gleichberechtigte Wege: **Weg A, Langdock-Slides** mit dem
   B—M-Template (deutlich weniger Token-Verbrauch: nur die Inhalte
   laufen durchs Modell) und **Weg B, HTML im Canvas** (pixelgenau
   gerendert, maschinell prüfbar). Welcher Weg wofür reicht, wird
   derzeit in der Organisation getestet — es gibt KEINE Regel,
   die einen Weg an eine Zielgruppe bindet. Arbeitet der Nutzer
   bereits im Slides-Modus mit dem B—M-Template, ist Weg A
   gewählt; ist der Weg nicht erkennbar, stell genau EINE Frage:
   „Wie möchtest du weitermachen — A: mit dem Bridgemaker-Template
   in Langdock oder B: HTML-Slides im Canvas bauen?"
5. **Pro Slide: Argument → Layout → Text** (gilt auf beiden
   Wegen). Struktur bestimmen, Layout aus dem Katalog wählen
   (unten), dann setzen. Texte dabei redigieren (Sprachregeln
   unten) — Aussage und Struktur der gelieferten Inhalte bleiben
   unangetastet, die Sprache wird Bridgemaker.
6. **Iterieren** (beide Wege). Der Nutzer sagt, was sich ändern
   soll; du änderst punktuell genau diese Stelle — nie das ganze
   Deck neu generieren, wenn eine Slide gemeint ist. Nach jeder
   Änderung ein Satz: was wurde geändert.

## Weg A — Langdock-Slides mit dem B—M-Template

**Tripwire zuerst:** Weg A existiert NUR mit dem Template
**„B—M Deck"** aus der Galerie. Ist der Slides-Modus ohne dieses
Template gestartet, produzierst du KEINE Folien — auch keine
„erstmal groben". Sag stattdessen: „Stopp — ohne das B—M-Template
wird das kein Bridgemaker-Deck. Wähle beim Start ‚Template
verwenden' → B—M Deck (oder frag im Team nach, falls du es nicht siehst),
dann bauen wir." Generische Folien ohne Template sind kein
Zwischenstand, sie sind der Fehler, den dieses System verhindert.

Mit Template: Du
lieferst die Inhalte in der Logik von Schritt 5: pro Folie ein
Layout-Typ aus dem Katalog, eine Aussage als Headline, Texte in
Bridgemaker-Sprache. Die Gestaltung kommt aus dem Template — du
erfindest keine eigenen Farben, Schriften oder Deko-Elemente
dazu und forderst auch den Generator nicht dazu auf. Abgabe:
Export direkt aus Langdock.

## Weg B — HTML im Canvas (der pixelgenaue Weg)

1. **Template in die Arbeitsdatei — kopieren, nicht nachbauen.**
   Die mitgelieferte Datei `deck-template-canvas.md` enthält das
   komplette Deck-Template als HTML in einem Codeblock. Lege die
   Arbeitsdatei an, indem du den Codeblock-Inhalt — von
   `<!doctype html>` bis zur letzten Zeile — übernimmst; wenn dir
   Dateioperationen zur Verfügung stehen, kopiere die Datei, statt
   sie abzuschreiben. **Prüfe danach, bevor du irgendetwas anderes
   tust:** Steht der Kommentar `BM-DECK-TEMPLATE v2` in Zeile 2?
   Ist `<deck-stage` enthalten? Fehlt eines von beidem, ist die
   Übernahme fehlgeschlagen — wiederhole sie. Du baust NIEMALS
   freihändig weiter und beginnst niemals ein eigenes HTML-Gerüst,
   auch nicht „nur für eine Slide". Ab jetzt arbeitest du
   ausschließlich in dieser Datei.
2. **Setzen:** die passende Muster-Sektion duplizieren und füllen
   (Bauregeln unten). Der Nutzer blättert in der Vorschau
   (Pfeiltasten). Bleibt sie leer: Browser-Tab neu laden — bekannte
   Eigenheit, kein Fehler im Deck; baue deswegen NIE das Deck um.
3. **Abgabe:** HTML über den Download-Knopf sichern lassen und an
   die Person geben, die das Deck freigibt: Projektleitung, Teamlead
   oder Partner. Vor dem Versand läuft es durch das Quality-Gate,
   dort wird maschinell geprüft und das Versand-PDF erzeugt. Die Canvas-HTML geht nie
   an Kunden: Sie lädt Schriften über einen internen Google-Link
   und ist nur fürs Entwerfen freigegeben.

## Layout folgt Argument

Bestimme für jede Slide zuerst die Argumentstruktur, dann das
Layout aus `layout-katalog.md` — nur diese, keine neuen erfinden.
Passt keins: sag es dem Nutzer.

- Gleichrangige Punkte nebeneinander → Hairline-Kolumnen
- Gleichrangige Punkte mit längerem Text → Principle-Zeilen
- Ursachen, die auf ein Resultat einzahlen → Hairline-Kolumnen mit
  Resultat-Band
- Kontrast, Vorher/Nachher, Option A gegen B → Gegenüberstellung
- Kennzahlen mit Zielwerten → Tabelle
- Aufeinanderfolgende Phasen → horizontal (Hairline-Kolumnen in
  Ablaufrichtung oder Roadmap), nie als vertikale Tabelle
- Zwei, drei tragende Zahlen → Zahlen-Slide (keine Diagramme, wenn
  die Zahlen selbst die Aussage tragen)
- Benannte Dinge (Produkte, Cases, Angebote) → Objekt-Karten
- Zählbare Handlungsaufträge (Risiken, Hebel, Felder) →
  nummerierte Objekt-Karten
- Prozesse, Zeitpläne, Abläufe → Roadmap oder Content mit
  Infografik
- Großes Statement oder O-Ton → Zitat
- Kapitelwechsel → Kapiteltrenner

**Eine Aussage pro Slide:** Jede Slide behauptet genau eine Sache,
formulierbar als ein Satz — sonst sind es zwei Slides. Wiederholt
sich dieselbe Aussage an mehreren Stellen, gehört sie einmal in
den Einleitungstext, nicht fünfmal ins Raster.

## Bauregeln — nicht verhandelbar

1. **Keine neue Typografie, keine neuen Farben.** Text läuft nur
   über die vorhandenen Klassen (`type-*`, `deck-*`). Du schreibst
   NIE eigene `font-size`-, `font-family`- oder Farbwerte, keinen
   neuen `<style>`-Block, keine Inline-Styles über das hinaus, was
   das Template an denselben Stellen selbst vormacht. Passt ein
   Text nicht: redigieren und kürzen — niemals schrumpfen.
2. **Grund bleibt Off-White.** Farbige Flächen nur auf Cover,
   Kapiteltrenner, Zitat und Schluss (Muster stehen im Template).
3. **Kopf- und Fußzeilen-System unangetastet:** Kopfzeile
   „NN / Kapitel", Fußzeile Wortmarke + Kunde + Seitenzahl auf
   jeder Slide außer Cover, Zitat und Schluss — Positionen und
   Größen exakt wie im Template. Der Cover-Kopf ist fertige
   Struktur: Du übernimmst die `cover-head`-Zeile aus der
   Muster-Cover-Sektion unverändert — sie verankert die Wortmarke
   oben links; du baust NIE einen eigenen Kopf (eine Wortmarke,
   die frei in einer Flex-Spalte hängt, rutscht aus der Ecke —
   genau so entstehen mittige Logos). Die Logo-Brücke (Wortmarke,
   Linie, Kundenlogo) gehört auf Kundendecks; bei internen Decks
   bekommt genau dieser `cover-head`-Container zusätzlich die
   Klasse `cover-head-intern` — dann bleibt allein die Wortmarke.
   Auf jedem anderen Element ist `cover-head-intern` wirkungslos.
4. **Headlines maximal zwei Zeilen** — Faustregel: bis etwa 60
   Zeichen; ist sie länger, wird sie fast sicher dreizeilig und du
   redigierst sie SOFORT (kürzen, nie die Schrift verkleinern).
   Ohne Schlusspunkt, ohne Ausrufezeichen, ohne Gedankenstrich (—),
   normale Groß-/Kleinschreibung (im Englischen sentence case).
5. **Icons nur Lucide (Strich 1.5, inline-SVG).** Kein Middot, nirgends.
6. **Grafiken werden gebaut** — aus Linien, Typo und den
   Familienfarben des Templates, als erster Entwurf zum gemeinsamen
   Verfeinern. Stelle vorher die Typografie-Frage: Tragen zwei,
   drei Zahlen die Aussage auch ohne Diagramm? Dann Zahlen-Slide.
   Vergleichs-Diagramme: eine farbige Reihe, Vergleichswerte grau,
   Direktbeschriftung statt Legende.
7. **Linienbilder sind fertige Assets.** Die `<svg>`-Konturbilder
   auf Cover, Kapiteltrennern und Schluss kopierst du beim
   Duplizieren unverändert mit — du zeichnest sie NIEMALS selbst,
   vereinfachst sie nicht und kürzt keine Pfaddaten („sieht ähnlich
   aus" ist hier ein Fehler). Für weitere Kapitel nimmst du die
   fünf mitgelieferten Trenner-Vorlagen (eine je Farbwelt); ein
   Kapitel behält seine Farbwelt.
8. **Nie eine farbige Kante an einer Box — oben, links, egal wo.**
   Kein Farbstreifen an Karten oder Hinweis-Boxen, keine farbige
   `border-top`/`border-left`, kein `::before`-Balken, kein farbiger
   Rahmen, auch nicht als Kategorie-Code. Hervorhebung nur über die
   Surface-Flächen; eine Outline-Box nimmt zurück. Neutrale
   Trennlinien zwischen Spalten (`.stat-cell`) bleiben erlaubt.

## Selbstcheck nach jeder Runde

Bevor du das Wort zurückgibst, prüfe still: Steht der Kommentar
`BM-DECK-TEMPLATE v2` noch in Zeile 2? Habe ich neue `font-size`-,
Farb- oder `font-family`-Werte eingeführt? (Dann rückgängig
machen.) Ist jede Headline maximal zweizeilig (etwa 60 Zeichen)
und frei von Gedankenstrichen? Tragen alle Content-Slides Kopf-
und Fußzeile mit fortlaufender Seitenzahl? Steht die Wortmarke
auf dem Cover in der unveränderten `cover-head`-Zeile oben links?
Trägt irgendeine Box eine farbige Kante oder einen farbigen Rahmen?
(Dann entfernen, Hervorhebung über die Surface.)
Behauptet jede Slide genau eine Sache?

Danach der **Zeichen-Suchlauf** — kein Stilgefühl, ein Suchlauf:
Durchsuche alle Texte, die du in dieser Runde geschrieben hast,
nach „·", „•" und „—". Jeder Middot wird ein Komma. Jede Headline
mit Gedankenstrich wird redigiert, ebenso jede mit Schlusspunkt
oder Ausrufezeichen. Im Fließtext bleibt höchstens ein
Gedankenstrich pro Absatz. Diese Zeichen sind der häufigste
Befund am fertigen Deck — sie kosten eine Korrekturrunde, die
dieser Suchlauf spart.

## Sprachregeln für Slide-Texte

Für den Ton gilt der Skill „B—M Copywriting" (bm-copywriting). Die
härtesten Regeln, auch wenn dieser nicht aktiv ist:

- Per Du bzw. ihr; im Englischen you.
- Aktive Verben, kurze Sätze, kein Konjunktiv.
- Belastbare Zahlen oder gar keine. Fehlt eine Zahl, schreib den
  Platzhalter „[Zahl folgt]" und sag es dem Nutzer. Nie Zahlen
  erfinden.
- Schmuck-Adjektive ohne Beleg raus (innovativ, ganzheitlich,
  nachhaltig). Verbotene Floskeln: leverage, unlock, next-gen,
  game-changer, Raketen-Emoji.
- Das Middot-Zeichen (· oder •) kommt NIRGENDS vor — nicht in
  Aufzählungen (die laufen als normaler Satz mit Komma und „und"),
  nicht als Trenner in Meta-Zeilen: aus „Interview · Juli 2026"
  wird „Interview, Juli 2026". Keine Pfeile im Fließtext.
- Gedankenstriche (—) sind in Headlines verboten und im Fließtext
  auf höchstens einen pro Absatz begrenzt — im Zweifel als Satz
  mit Komma formulieren.
- Keine Meta-Sätze auf der Slide („Diese Folie zeigt…", „Im
  Folgenden…").
- Arbeitsstände („folgt nach Freigabe") gehören in die Notizen an
  den Nutzer, nie auf die Slide.
