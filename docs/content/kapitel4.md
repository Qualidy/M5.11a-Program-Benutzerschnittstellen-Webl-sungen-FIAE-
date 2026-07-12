# Kapitel 4 – Barrierefreie Gestaltung

<div class="kurs-progress">
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step active"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
</div>

<div class="lernziele" markdown>
<h3>Was du in diesem Kapitel lernst</h3>

- Warum **Barrierefreiheit** wichtig ist – für Menschen und rechtlich (BFSG, BITV, WCAG)
- Die vier **WCAG-Prinzipien** (wahrnehmbar, bedienbar, verständlich, robust) und die Stufen A/AA/AAA
- Wie du **Struktur, Kontrast, Tastaturbedienung und Alternativtexte** barrierefrei umsetzt
- Wie du Barrierefreiheit **prüfst** (Tastatur-Test, Kontrast-Check, Screenreader)
</div>

---

## So gehst du vor

1. Lies die Inhalte und probiere die Beispiele direkt aus (z. B. Tab-Taste im Browser).
2. Bearbeite die **Kurzübungen** der Reihe nach.
3. Arbeite den **Workshop** durch – dort prüft ihr euer Konzept auf Barrieren.

---

## 4.1 Warum Barrierefreiheit?

**Barrierefreiheit** (Accessibility, oft **a11y**) bedeutet: So gestalten, dass **möglichst alle Menschen** die Anwendung nutzen können – auch mit Seh-, Hör-, motorischen oder kognitiven Einschränkungen.

- **Menschlich:** Ausschluss vermeiden, Teilhabe ermöglichen.
- **Rechtlich:** In Deutschland verpflichtet u. a. das **Barrierefreiheitsstärkungsgesetz (BFSG, ab 2025)** viele Anbieter; öffentliche Stellen nach **BITV**.
- **Praktisch:** Barrierefreie Seiten sind oft **für alle besser** – klarere Struktur, bessere Bedienung, besseres SEO (Curb-Cut-Effekt).

---

## 4.2 WCAG & die vier Prinzipien (POUR)

Die **Web Content Accessibility Guidelines (WCAG)** sind der internationale Standard. Ihr Kern sind vier Prinzipien:

| Prinzip | Bedeutung | Beispiel |
|---|---|---|
| **P** – Wahrnehmbar | Inhalte müssen wahrnehmbar sein | Alternativtexte für Bilder, ausreichender Kontrast |
| **O** – Bedienbar | Alles per Tastatur/verschiedenen Eingaben nutzbar | keine Maus-Pflicht, genug Zeit |
| **U** – Verständlich | Inhalt & Bedienung verständlich | klare Sprache, vorhersehbares Verhalten |
| **R** – Robust | funktioniert mit Hilfstechnik | valides HTML, korrekte Semantik |

**Konformitätsstufen:** **A** (Minimum) → **AA** (üblicher Zielwert) → **AAA** (höchste Stufe). In der Praxis ist meist **AA** das Ziel.

---

## 4.3 Struktur & Semantik

Screenreader „lesen" die Struktur einer Seite. Deshalb gilt: **richtige HTML-Elemente statt reiner Optik**.

- **Überschriften** in korrekter Reihenfolge (`<h1>` → `<h2>` → `<h3>`), keine Sprünge, kein „h2 nur weil es kleiner aussieht".
- **Landmarks** nutzen: `<header>`, `<nav>`, `<main>`, `<footer>` (mehr in Kapitel 5).
- **Listen** als `<ul>`/`<ol>`, nicht als optisch nachgebaute Absätze.

```html
<main>
  <h1>Termin buchen</h1>
  <section>
    <h2>Freie Termine</h2>
    ...
  </section>
</main>
```

!!! danger "Anti-Pattern"
    `<div class="button" onclick="...">` ist für die Tastatur und Screenreader **kein** Button. Nutze `<button>`. Semantik ist Barrierefreiheit.

---

## 4.4 Kontrast & Farbe

- **Kontrast:** Text zu Hintergrund muss ausreichend kontrastreich sein. WCAG AA fordert mindestens **4,5:1** für normalen Text (**3:1** für große Schrift).
- **Farbe nicht allein:** Informationen dürfen **nicht nur** über Farbe transportiert werden (z. B. „rotes Feld = Fehler"). Ergänze Text/Icon, sonst sind Farbfehlsichtige ausgeschlossen.

!!! tip "Prüfen"
    Kontraste prüfst du mit Tools wie dem Kontrast-Checker in den Browser-DevTools oder Online-Tools. Für „Farbe nicht allein": Screenshot in Graustufen ansehen – ist alles noch verständlich?

---

## 4.5 Tastaturbedienung & Fokus

Viele Menschen bedienen das Web **nur mit der Tastatur** (oder tastaturähnlichen Hilfsmitteln).

- Alle interaktiven Elemente per **Tab** erreichbar, per **Enter/Space** auslösbar.
- **Sichtbarer Fokus:** Das aktuell fokussierte Element muss klar erkennbar sein (Fokus-Ring nicht entfernen!).
- **Logische Reihenfolge:** Die Tab-Reihenfolge folgt der Lese-/Bedienreihenfolge.
- **Skip-Link:** „Zum Inhalt springen" hilft, wiederkehrende Navigation zu überspringen.

!!! example "Sofort ausprobieren"
    Öffne eine Website und drücke wiederholt ++tab++. Siehst du immer, wo du gerade bist? Kommst du überall hin? Falls nicht: Barriere gefunden.

---

## 4.6 Alternativtexte & ARIA

- **Alternativtext (`alt`):** beschreibt den **Zweck/Inhalt** eines Bildes für Menschen, die es nicht sehen.
    - Informativ: `alt="Praxis-Eingang mit Rollstuhlrampe"`
    - Dekorativ (rein schmückend): leeres `alt=""` → Screenreader überspringt es.
- **Labels:** Jedes Formularfeld braucht ein verknüpftes `<label>` (Kapitel 7).
- **ARIA** (`aria-label`, `aria-describedby`, Rollen) ergänzt Semantik dort, wo HTML nicht reicht.

!!! warning "Erste ARIA-Regel"
    „No ARIA is better than bad ARIA." Nutze **zuerst** das richtige HTML-Element. ARIA ist nur die Ergänzung, kein Ersatz für Semantik.

---

## 4.7 Barrierefreiheit prüfen

| Prüfung | Wie |
|---|---|
| Tastatur | komplette Bedienung nur mit Tastatur durchspielen |
| Kontrast | Kontrast-Checker / DevTools |
| Semantik/Struktur | HTML validieren, Überschriften-Gliederung prüfen |
| Automatische Tools | z. B. Lighthouse, axe, WAVE |
| Screenreader | mit VoiceOver (macOS), NVDA (Windows) testen |

!!! note "Automatik reicht nicht"
    Automatische Tools finden nur ca. **30–40 %** der Probleme. Der **manuelle Tastatur- und Screenreader-Test** ist unverzichtbar.

---

## Kurzübungen

{{ task(file="tasks/tag4_01.yaml") }}

{{ task(file="tasks/tag4_02.yaml") }}

{{ task(file="tasks/tag4_03.yaml") }}

---

## Workshop

{{ task(file="tasks/workshop_k4.yaml") }}
