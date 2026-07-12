# Kapitel 5 – HTML5 & CSS3

<div class="kurs-progress">
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step active"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
</div>

<div class="lernziele" markdown>
<h3>Was du in diesem Kapitel lernst</h3>

- Die **Grundstruktur** eines HTML5-Dokuments und **semantische Elemente**
- Wie du CSS einbindest, mit **Selektoren** arbeitest und das **Box-Modell** verstehst
- Moderne Layouts mit **Flexbox** und **CSS Grid**
- **Responsive Design** mit Media Queries nach dem Prinzip *Mobile First*
</div>

---

## So gehst du vor

1. Lies die Inhalte und tippe die Codebeispiele selbst ab – nicht nur lesen.
2. Bearbeite die **Kurzübungen** der Reihe nach.
3. Arbeite den **Workshop** durch – dort setzt ihr eure Wireframes als echte Seite um.

---

## 5.1 HTML5-Grundstruktur & Semantik

**HTML** beschreibt die **Struktur und Bedeutung** von Inhalten – nicht das Aussehen (das ist CSS).

```html
<!DOCTYPE html>
<html lang="de">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Termin buchen</title>
    <link rel="stylesheet" href="style.css">
  </head>
  <body>
    <header>...</header>
    <nav>...</nav>
    <main>...</main>
    <footer>...</footer>
  </body>
</html>
```

**Semantische Elemente** sagen aus, *was* ein Bereich ist – wichtig für Barrierefreiheit (Kapitel 4) und SEO:

| Element | Bedeutung |
|---|---|
| `<header>` | Kopfbereich (Logo, Titel) |
| `<nav>` | Navigation |
| `<main>` | Hauptinhalt (einmal pro Seite) |
| `<section>` | thematischer Abschnitt |
| `<article>` | eigenständiger Inhalt |
| `<aside>` | Nebeninhalt |
| `<footer>` | Fußbereich |

!!! danger "Div-Suppe vermeiden"
    Nicht alles ist ein `<div>`. Nutze das Element mit der **richtigen Bedeutung**. `<div>`/`<span>` nur, wenn es kein passendes semantisches Element gibt.

---

## 5.2 Wichtige Inhaltselemente

- Überschriften `<h1>`–`<h6>` (nur **ein** `<h1>` pro Seite, keine Ebenen überspringen)
- Text: `<p>`, `<strong>` (wichtig), `<em>` (betont)
- Listen: `<ul>`, `<ol>`, `<li>`
- Links: `<a href="...">`
- Bilder: `<img src="..." alt="...">`
- Tabellen: `<table>` mit `<thead>`/`<tbody>`
- Formulare: `<form>`, `<label>`, `<input>` (Kapitel 7)

---

## 5.3 CSS einbinden, Selektoren, Box-Modell

**CSS** (Cascading Style Sheets) bestimmt das **Aussehen**. Bevorzugt in einer **externen Datei** (Trennung von Struktur und Gestaltung).

```css
/* Selektor { Eigenschaft: Wert; } */
h1 { color: #1a1a1a; }              /* Element */
.btn { background: #0066cc; }        /* Klasse */
#hero { padding: 2rem; }             /* ID */
nav a:hover { text-decoration: underline; }  /* Pseudo-Klasse */
```

**Box-Modell:** Jedes Element ist eine Box aus *Inhalt → padding → border → margin*.

```css
.card {
  box-sizing: border-box; /* Breite inkl. padding & border */
  padding: 1rem;
  border: 1px solid #ddd;
  margin-bottom: 1rem;
}
```

!!! tip "box-sizing: border-box"
    Setze global `* { box-sizing: border-box; }`. Dann rechnet der Browser `padding` und `border` in die angegebene Breite ein – das erspart dir viele Layout-Überraschungen.

---

## 5.4 Layout mit Flexbox & Grid

**Flexbox** – für eindimensionale Anordnungen (Zeile *oder* Spalte):

```css
.toolbar {
  display: flex;
  justify-content: space-between; /* horizontale Verteilung */
  align-items: center;            /* vertikale Ausrichtung */
  gap: 1rem;
}
```

**CSS Grid** – für zweidimensionale Layouts (Zeilen *und* Spalten):

```css
.cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
}
```

!!! info "Wann was?"
    **Flexbox** für Elemente in einer Reihe/Spalte (Navigationsleiste, Button-Gruppe). **Grid** für ganze Seitenraster (Kartengitter, Layout aus Kopf/Inhalt/Fuß).

---

## 5.5 Responsive Design (Mobile First)

Responsive Design bedeutet: Das Layout passt sich der Bildschirmgröße an. Basis sind der **Viewport-Meta-Tag** (siehe 5.1), **flexible Einheiten** und **Media Queries**.

```css
/* Mobile First: Basis-Stil für kleine Screens */
.cards { grid-template-columns: 1fr; }

/* Ab 768px: mehr Spalten */
@media (min-width: 768px) {
  .cards { grid-template-columns: repeat(3, 1fr); }
}
```

- **Relative Einheiten** bevorzugen: `rem`, `em`, `%`, `fr`, `vw/vh` statt fester `px`.
- **Bilder** flexibel: `img { max-width: 100%; height: auto; }`.
- **Breakpoints** an Inhalten ausrichten, nicht an konkreten Geräten.

!!! example "Mobile First denken"
    Beginne mit dem einspaltigen Handy-Layout. Füge mit `min-width`-Media-Queries schrittweise mehr hinzu. So bleibt der Fokus auf dem Wesentlichen (siehe Kapitel 1).

---

## 5.6 Gute Praxis

- **Struktur (HTML) und Gestaltung (CSS) trennen** – keine `style`-Attribute im HTML.
- **Konsistente Benennung** von Klassen (z. B. `.card`, `.card__title`).
- **Validieren:** HTML mit dem W3C-Validator, damit Struktur robust bleibt (Kapitel 4: „Robust").
- **Wiederverwendbare Bausteine** statt Copy-Paste (führt zu Kapitel 9: Modularität).

---

## Kurzübungen

{{ task(file="tasks/tag5_01.yaml") }}

{{ task(file="tasks/tag5_02.yaml") }}

{{ task(file="tasks/tag5_03.yaml") }}

---

## Workshop

{{ task(file="tasks/workshop_k5.yaml") }}
