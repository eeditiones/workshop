---
_class: lead
_paginate: skip
_header: ''
backgroundColor: #fff
paginate: true
header: '<div style="display: flex; justify-content: space-between; align-items: center; width: 100%;"><img src="images/tei-publisher-logo-color.svg" width="220px" style="margin: 0;"><img src="images/e-editiones-logo-color-for-light-bg-05.svg" width="120px" style="margin: 0;"></div>'
marp: true
incremental: false
---

<style>
section {
  padding-top: 3rem !important;
}
header {
  padding: 0.5rem 1rem;
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  width: 100%;
  margin: 0;
  box-sizing: border-box;
  z-index: 1;
}
header div {
  display: flex;
  justify-content: space-between;
  align-items: center;
  width: 100%;
}
.images {
  display: flex;
  justify-content: space-between;
  align-items: center;
  width: 100%;
  margin-top: 1rem;
}
section .fill-below {
  display: block;
  max-width: 100%;
  max-height: calc(100vh - 20rem);
  object-fit: contain;
  margin: 0.5rem auto 0;
}
section .anim {
  display: block;
  width: 100%;
  height: auto;
  margin: 1rem auto 0;
}
section.lead {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 2rem;
  text-align: left;
}
section.lead .opening {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 3rem;
  width: 100%;
}
section.lead .opening__text {
  flex: 1 1 auto;
  min-width: 0;
}
section.lead .opening__logo {
  flex: 0 0 auto;
  width: 14rem;
  height: auto;
  margin: 0;
}
section.chapter {
  background: #1f6f78;
  color: #fff;
  justify-content: center;
}
section.chapter h1, section.chapter h2 {
  color: #fff;
}
section.chapter header {
  display: none;
}
.split {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 2rem;
  width: 100%;
  height: 100%;
}
.split__text {
  flex: 1 1 42%;
  min-width: 0;
}
.split__media {
  flex: 0 1 55%;
  max-width: 55%;
  margin: 0;
  border-radius: 0.4rem;
  box-shadow: 0 0.4rem 1.2rem rgba(0, 0, 0, 0.12);
}
.cols {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2rem;
}
.task {
  background: #e2f0f1;
  border-left: 6px solid #1f6f78;
  padding: 0.4rem 1rem;
  margin: 0.4rem 0;
}
.placeholder {
  border: 3px dashed #9fb3b5;
  color: #6b7f82;
  padding: 3rem;
  text-align: center;
  border-radius: 0.6rem;
}
table {
  font-size: 0.8em;
}
</style>

<div class="opening">
<div class="opening__text">

# Einführung in TEI Publisher und das TEI Processing Model

Workshop UB Frankfurt · Teil 1

Wolfgang Meier

</div>
<img class="opening__logo" src="images/tei-publisher-logo-color.svg" alt="TEI Publisher">
</div>

---

<!-- _class: chapter -->
<!-- _paginate: skip -->
<!-- _header: '' -->
<!-- _backgroundColor: #1f6f78 -->
<!-- _color: #fff -->

# TEI Publisher und Jinks

---

# TEI Publisher

![bg right:33%](images/map.png)
- startet 2015 als Referenzimplementierung des TEI Processing Model
- vollständiger Werkzeugkasten für die Publikation digitaler Editionen
- Graswurzelprojekt, koordiniert von __e-editiones__

---

# e-editiones

+ gemeinnütziger Verein, gegründet 2020 mit Sitz in St. Gallen, Schweiz
+ keine kommerzielle Ausrichtung, Vorstand arbeitet ehrenamtlich
+ Einnahmen ausschließlich über Mitgliedsbeiträge
+ TEI Publisher Entwicklung wird vor allem über Projekte querfinanziert

---

# Vision

- „One size fits all“ funktioniert in den Geisteswissenschaften selten
- wiederverwendbare, modulare Komponenten, die sich neu anordnen und kombinieren lassen
- sinnvolle Standardvorgaben, wo möglich, ohne die Erweiterbarkeit einzuschränken

---

# TEI Publisher 10 und 11

+ zerlegt den Kern in kleine, modulare __Profile__
+ Profile lassen sich anpassen und neu kombinieren
+ aktuelle Version 11: u. a. DOCX-Ausgabe, DTS 1.0, JATS, SEO, überarbeitetes JinnTap

---

<img class="anim" src="images/anim-jinks-profiles.svg" alt="Jinks setzt Editionen aus Profilen zusammen">

<!--
Animation: Base, dann drei Features, dann Theme, dann der Rahmen des Blueprints, am Ende die fertige Edition.
-->

---

# Profile

+ __Base__: Kern-API von TEI Publisher und abstraktes Seitenlayout, ohne Gestaltung
+ __Feature__: eine Funktion, z. B. IIIF-Viewer, Register, Landing Page, Docker
+ __Theme__: Farben, Typografie, Look & Feel
+ __Blueprint__: vollständige Vorlage für einen Anwendungsfall, z. B. Monographie, Korrespondenz, Wörterbuch

---

<img class="anim" src="images/tp9-vs-tp10.svg" alt="TEI Publisher 9: zentrale Anwendung mit Kopien; TEI Publisher 10: Profile, die Jinks zu Anwendungen zusammensetzt">

<!--
Links: In TP 9 gab es eine zentrale Anwendung. Der App-Generator hat daraus eine Kopie für jedes Projekt erzeugt, die dann eigenständig angepasst wurde. Jedes Update musste von Hand nachgezogen werden und kollidierte mit den lokalen Anpassungen.
Rechts: In TP 10 gibt es keine zentrale Anwendung mehr, nur noch eine Sammlung von Bauteilen (Profilen). Benutzer stellen daraus ihre Anwendung zusammen. Jinks verwaltet die Profile und spielt Updates kontrolliert ein; lokale Änderungen werden erkannt und nicht überschrieben. Die Animation zeigt ein Update, das über Jinks in alle drei Editionen läuft.
-->

---

# `config.json`: Konfiguration statt Programmierung

```json
{
  "label": "Laks-Briefe",
  "extends": ["base10", "theme-base10", "iiif"],
  "defaults": {
    "data": "/db/apps/laks-data/data",
    "data-default": "letters"
  },
  "theme": {
    "colors": { "palette": "green" }
  },
  "menu": { "language": false, "login": false }
}
```

<!--
Vereinfachtes Beispiel. Wichtig ist die Idee: Jedes Profil bringt seine Einstellungen mit, die Edition überschreibt nur, was sie anders haben will.
-->

---

# Seitenlayout und Theming

![bg contain vertical right:50%](images/layout-regions1.png)
![bg contain right:50%](images/layout-regions2.png)

+ Base liefert nur ein _abstraktes Seitenlayout_
+ die gesamte Gestaltung kommt aus Theme-Profilen
+ Profile fügen Bausteine in definierte Bereiche ein

---

<img class="anim" src="images/anim-plattform.svg" alt="Ein eigener Blueprint als gemeinsame Basis">

---

<!-- _class: chapter -->
<!-- _paginate: skip -->
<!-- _header: '' -->
<!-- _backgroundColor: #1f6f78 -->
<!-- _color: #fff -->

# Das TEI Processing Model

---

# Darstellung als Regelwerk

+ dieselbe TEI-Quelle soll im Web, im Druck, als E-Book erscheinen
+ Darstellungsregeln gehören nicht in Programmcode, sondern in die __ODD__
+ seit 2016 offizieller Teil der TEI Guidelines

---

<img class="anim" src="images/anim-processing-model.svg" alt="Vom TEI-Element über die ODD-Regel zur Ausgabe">

<!--
Animation: Für jedes Element wird die passende Regel gesucht. Bei ref gibt es zwei Modelle: das erste mit Bedingung greift für Bibelstellen (@type='can'), alle anderen Verweise werden Links. Beispiele aus Barths Brief an Thurneysen vom 31.1.1920.
-->

---

# Behaviours

+ abstrakte Formatierungsaktionen: `inline`, `block`, `heading`, `list`, `link`, `note` …
+ medienneutral: was „block“ bedeutet, entscheidet das Ausgabeformat

![bg contain right:60%](images/behaviours.png)

---

# Den TEI-Baum durchlaufen

+ vom Wurzelelement nach unten
+ gibt es eine `elementSpec`?
+ Bedingungen prüfen
+ __erstes passendes Modell__ anwenden

![bg contain right:50%](images/transforming.png)

---

![h:12cm](images/elementSpec-xml.png)

---

![h:12cm](images/elementSpec-editor.png)

---

# Mehrere Modelle und Prädikate

![bg contain right:50%](images/multiple-models.png)

+ nur das __erste passende Modell__ wird angewendet
+ passend: ohne Prädikat oder mit Prädikat, das wahr ist
+ `@predicate` ist ein XPath-Ausdruck
+ einfach und vorhersagbar

---

# XPath in drei Minuten

| Ausdruck | Bedeutung |
|---|---|
| `@rend = 'sup'` | Attribut rend hat den Wert sup |
| `@place` | das Element hat ein Attribut place |
| `abbr and expan` | das Element enthält eine abbr und eine expan |
| `abbr[1]` | das erste Kindelement abbr |
| `profileDesc/textClass/keywords` | Pfad nach unten, Schritt für Schritt |
| `(title, keywords)` | mehrere Dinge nacheinander |
| `'↗'` | ein fester Text |

---

# Gestaltung: CSS

<div class="cols">
<div>

+ `outputRendition` für __editorische__ Auszeichnung: fett, kursiv, Klammern für Ergänzungen
+ allgemeine Typografie gehört ins Theme, nicht in die ODD

</div>
<div>

| inline | block |
|---|---|
| `font-weight: bold;` | `margin: 1rem 0;` |
| `font-style: italic;` | `text-align: center;` |
| `color: #a33a2c;` | `padding: 0.5rem;` |
| `font-variant: small-caps;` | |

</div>
</div>

---

<!-- _class: chapter -->
<!-- _paginate: skip -->
<!-- _header: '' -->
<!-- _backgroundColor: #1f6f78 -->
<!-- _color: #fff -->

# Erste Schritte mit dem TEI Processing Model

---

# Zwei Implementierungen, eine ODD

<div class="cols">
<div>

### tei-publisher-lib

+ übersetzt die ODD in XQuery
+ läuft in eXist-db
+ Grundlage aller TEI-Publisher-Editionen

</div>
<div>

### Open Processing Model (OPM)

+ übersetzt die ODD in Python
+ Kommandozeile, schnell, keine Datenbank
+ Web, Druck (Typst), EPUB, DOCX, Markdown

</div>
</div>

__Dieselben ODDs funktionieren in beiden.__

---

# OPM Studio: unsere Übungsumgebung

+ läuft komplett im Browser, keine Installation
+ links die ODD, rechts die Vorschau
+ Änderungen sofort sichtbar
+ Ausgabeformat umschaltbar

__Adresse:__ `https://eeditiones.github.io/opm-studio/`

<!--
Alles, was ihr hier lernt, gilt eins zu eins für TEI Publisher. OPM Studio spart uns nur die Datenbank.
-->

---

# Hands-on 1: Briefedition Alfred Escher

+ fünf Briefe aus der [Briefedition Alfred Escher](https://www.briefedition.alfred-escher.ch), mit Personen- und Ortsregister
+ Faksimiles kommen per IIIF vom Bildserver
+ das Projekt ist fertig eingerichtet, nur die ODD ist noch „nackt“

__Unsere Briefe:__

+ `K_5297`: August von Gonzenbach an Escher, Florenz, 2. Mai 1870
+ `K_1231`: Escher an Andreas Rudolf von Planta, 21. August 1853

<!--
Projekt in OPM Studio öffnen (TODO: wie wird das Projekt verteilt?). Zuerst ohne Änderungen rendern lassen und gemeinsam anschauen, was fehlt: hochgestellte Buchstaben, Ergänzungen, Abkürzungen.
-->

---

# Aufgaben

<div class="task">

__1. Hochgestellte Buchstaben__ (K_5297): `hi[@rend='sup']` hochstellen, per `outputRendition`

</div>
<div class="task">

__2. Ergänzungen__ (K_5297): `add` in Winkel ⌜ … ⌝ setzen, ohne die Zeichen in den Text zu schreiben

</div>
<div class="task">

__3. Abkürzungen__ (K_1231): im Text soll die Abkürzung stehen (`Hr.`), die Auflösung erscheint beim Darüberfahren

</div>

__Bonus:__ Schlagwörter aus dem `teiHeader` unter dem Titel als Liste anzeigen (K_1231)

---

# Hilfestellung: Hochstellen und Ergänzungen

```xml
<elementSpec ident="hi" mode="change">
  <model predicate="@rend = 'sup'" behaviour="inline">
    <outputRendition>vertical-align: super; line-height: 0;</outputRendition>
  </model>
  <model behaviour="inline" useSourceRendition="true"/>
</elementSpec>

<elementSpec ident="add" mode="change">
  <model behaviour="inline">
    <outputRendition scope="before">content: "⌜";</outputRendition>
    <outputRendition scope="after">content: "⌝";</outputRendition>
  </model>
</elementSpec>
```

<!--
Erst nach 10–15 Minuten zeigen. scope="before|after" erzeugt CSS-Pseudo-Elemente ::before/::after. Die Zeichen sind U+231C und U+231D. line-height: 0 verhindert, dass die Zeile mit dem hochgestellten Buchstaben höher wird.
-->

---

# Hilfestellung: Abkürzungen

```xml
<elementSpec ident="choice" mode="change">
  <model predicate="sic and corr" behaviour="alternate">
    <param name="default" value="corr[1]"/>
    <param name="alternate" value="sic[1]"/>
  </model>
  <model predicate="abbr and expan" behaviour="alternate">
    <param name="default" value="abbr[1]"/>
    <param name="alternate" value="expan[1]"/>
  </model>
</elementSpec>
```

+ `alternate`: `default` steht im Text, `alternate` im Popup
+ Achtung: `mode="change"` ersetzt __alle__ Modelle, also die anderen mitnehmen

<!--
In teipublisher.odd steht die Reihenfolge umgekehrt: Auflösung im Text, Abkürzung im Popup. Für Schnelle: ref[@type='sum'] (Verweis auf die Zusammenfassung) als Pfeil ↗ darstellen: <model predicate="@type='sum'" behaviour="inline"><param name="content" value="'&#x2197;'"/></model> als erstes Modell in ref.
-->

---

# Hilfestellung: Schlagwörter

```xml
<elementSpec ident="teiHeader" mode="change">
  <model behaviour="block">
    <param name="content"
      value="(fileDesc/titleStmt/title, profileDesc/textClass/keywords)"/>
  </model>
</elementSpec>
<elementSpec ident="keywords" mode="change">
  <model behaviour="list"/>
</elementSpec>
<elementSpec ident="term" mode="change">
  <model behaviour="listItem"/>
</elementSpec>
```

```css
.tei-keywords li { display: inline; }
.tei-keywords > li + li::before { content: ", "; }
```

<!--
teiHeader hat in teipublisher.odd viele Modelle (breadcrumb, title, metadata-panel …): nur das letzte, allgemeine Modell ändern, die anderen stehen lassen. Das CSS gehört in odd/custom.css. Ohne font-size-Trick bleibt vor dem Komma ein Leerzeichen; Lösung: .tei-keywords { font-size: 0 } und .tei-keywords li { font-size: 1rem }.
-->

---

<!-- _class: chapter -->
<!-- _paginate: skip -->
<!-- _header: '' -->
<!-- _backgroundColor: #1f6f78 -->
<!-- _color: #fff -->

# Test-Durchlauf: eine Edition mit IIIF

---

# Wie das TEI auf Faksimiles verweist

```xml
<pb n="1" facs="#s1"/>
…
<facsimile>
  <surface xml:id="s1">
    <graphic url="K_1231_1r_crop_rs.jpg"/>
  </surface>
</facsimile>
```

+ jeder Seitenumbruch (`pb`) zeigt mit `@facs` auf eine `surface`
+ dort steht der Name des Bildes
+ TEI Publisher setzt daraus und aus der Adresse des Bildservers die IIIF-Adresse zusammen

<!--
Escher-Brief K_1231. Aus base_uri + graphic/@url wird die Bildadresse beim Bildserver von sources-online.org.
-->

---

# Schritt 1: Anwendung anlegen

+ in Jinks eine neue Anwendung anlegen
+ Kürzel: `workshop`
+ ein (leeres) ODD hinzufügen: `custom.odd`
+ als Profil nur __IIIF__ auswählen
+ *Apply*

---

# Schritt 2: Daten hochladen

+ in OPM Studio das Projekt als ZIP speichern und entpacken
+ in Jinks den Reiter __Files__ öffnen
+ die Sammlungen `data/letters` und `data/registers` anlegen
+ die Briefe nach `data/letters`, die Register nach `data/registers` hochladen
+ ODD nach `resources/odd`

---

# Schritt 3: ersetztes ODD neu kompilieren

+ in Jinks unter _Actions_: `Fix ODDs`

---

# Schritt 4: konfigurieren

```json
"defaults": {
  "view": "single"
},
"features": {
  "iiif": {
    "enabled": true,
    "type": "iiif",
    "viewer": "pb-facsimile",
    "base_uri": "https://media.sources-online.org/iiif/2/escher!"
  }
}
```

+ einen Brief öffnen: Text und Faksimile nebeneinander

<!--
view "single": der Brief wird als Ganzes angezeigt, nicht seitenweise. Die vorhandenen Einträge in "defaults" bleiben stehen, nur "view" ändern.
-->

---

# Wenn noch Zeit ist

+ Farbpalette wechseln (`theme.colors.palette`)
+ Menü aufräumen: Suche, Login, Sprachwahl ausblenden
+ Feature __Landing Page__ aktivieren
+ Feature __Registers__ aktivieren

```json
"menu": {
  "language": false,
  "search": false,
  "login": false
}
```

---

<!-- _class: chapter -->
<!-- _paginate: skip -->
<!-- _header: '' -->
<!-- _backgroundColor: #1f6f78 -->
<!-- _color: #fff -->

# Workflow-Unterstützung
</div>
</div>

<!--
Bewusst als Diskussionsgrundlage: Die Aufteilung muss die GU selbst festlegen.
-->

---

# Annotieren im Browser

![bg contain right:55%](images/annotation-editor.png)

+ Entitäten, textkritische Anmerkungen, analytische Auszeichnung direkt im gelesenen Text markieren
+ Verknüpfung mit Normdaten

<!--
Demo: https://tei-publisher.org/exist/apps/tp-workbench/browse.html → "Annotate". Gut geeignet, um vorhandene Transkriptionen nachträglich anzureichern.
-->

---

# JinnTap: TEI bearbeiten wie in einem Textprogramm

![bg contain right:33%](images/jinntap.png)

+ Texte direkt im Browser schreiben und auszeichnen
+ Werkzeugleiste statt spitzer Klammern: Absätze, Hervorhebungen, Anmerkungen, Personen, Orte
+ Attribute im Formular unten bearbeiten
+ das Dokument bleibt TEI, kein Umweg über Word
+ für neue Transkriptionen und Korrekturen

<!--
Demo: https://tei-publisher.org/exist/apps/tp-workbench/browse.html → "Edit in JinnTap". Annotationseditor = vorhandenen Text anreichern; JinnTap = Text selbst bearbeiten.
-->

---

# Weiterlesen und mitmachen

+ TEI Publisher: [teipublisher.org](https://teipublisher.org)
+ Dokumentation: [teipublisher.com/…/documentation.xml](https://teipublisher.com/exist/apps/tei-publisher/doc/documentation.xml)
+ Open Processing Model: [opm.e-editiones.org](https://opm.e-editiones.org)
+ Community: [e-editiones.org](https://e-editiones.org/), Slack
+ Workshop-Materialien: [github.com/eeditiones/workshop](https://github.com/eeditiones/workshop)