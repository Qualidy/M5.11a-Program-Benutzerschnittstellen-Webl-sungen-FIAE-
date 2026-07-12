# Kapitel 3 – UI/UX-Design & Informationsarchitektur

<div class="kurs-progress">
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step active"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
</div>

<div class="lernziele" markdown>
<h3>Was du in diesem Kapitel lernst</h3>

- Den Unterschied zwischen **UI** (Oberfläche) und **UX** (Nutzungserlebnis)
- Wie du eine **Informationsarchitektur (IA)** aufbaust: Inhalte strukturieren, gruppieren, benennen
- Gängige **Navigations- und Interaktionsmuster** und wann du sie einsetzt
- Wie du Ideen als **Wireframes** und **Mockups** festhältst – und wann welcher Detailgrad passt
</div>

---

## So gehst du vor

1. Lies die Inhalte und achte darauf, wie Struktur, Navigation und Layout zusammenhängen.
2. Bearbeite die **Kurzübungen** der Reihe nach.
3. Arbeite den **Workshop** durch – dort entwerft ihr das UX-Konzept eures Projekts.

---

## 3.1 UI vs. UX

- **UI (User Interface):** das *Sichtbare* – Buttons, Farben, Typografie, Abstände.
- **UX (User Experience):** das *Erlebnis* – wie leicht, schnell und angenehm ein Ziel erreicht wird.

!!! example "Bild dazu"
    Eine schöne Türklinke ist **UI**. Ob die Tür leicht aufgeht, sich in die richtige Richtung öffnet und du sofort verstehst, wie sie funktioniert, ist **UX**. Eine hübsche, aber verwirrende Oberfläche hat gutes UI und schlechtes UX.

---

## 3.2 Informationsarchitektur (IA)

Die **Informationsarchitektur** legt fest, **wie Inhalte strukturiert, gruppiert und benannt** werden, damit Nutzer sich zurechtfinden. Ein zentrales Werkzeug ist die **Sitemap**: eine Baumstruktur aller Seiten.

```mermaid
flowchart TD
    A[Startseite] --> B[Termine]
    A --> C[Meine Buchungen]
    A --> D[Praxis-Info]
    B --> B1[Termin suchen]
    B --> B2[Termin buchen]
    D --> D1[Öffnungszeiten]
    D --> D2[Anfahrt]
```

**Methoden zur IA-Findung:**

- **Card Sorting:** Nutzer sortieren Inhaltskarten in Gruppen → zeigt, wie *sie* denken.
- **Sinnvolle Benennung:** Menüpunkte in der Sprache der Nutzer, nicht in Fachjargon.
- **Flache Hierarchien:** möglichst wenige Klicks bis zum Ziel.

!!! tip "Faustregel"
    Nutzer sollten jederzeit wissen: **Wo bin ich? Wie kam ich hierher? Wohin kann ich als Nächstes?**

---

## 3.3 Navigationsmuster

| Muster | Einsatz |
|---|---|
| **Globale Navigation** (Kopfzeile) | Hauptbereiche, immer sichtbar |
| **Breadcrumb** (Brotkrumen) | Tiefe Strukturen, zeigt den Pfad |
| **Tabs / Reiter** | Wechsel zwischen gleichrangigen Ansichten |
| **Hamburger-Menü** | Platzsparend auf Mobilgeräten |
| **Suche** | Große Inhaltsmengen |

!!! warning "Hamburger mit Bedacht"
    Das Hamburger-Menü versteckt Navigation. Auf Mobilgeräten sinnvoll, auf großen Screens verschenkt es oft Sichtbarkeit für wichtige Ziele.

---

## 3.4 Interaktionsmuster

Interaktionsmuster sind wiederkehrende Lösungen für „Wie reagiert die Oberfläche auf mich?".

- **Feedback:** Jede Aktion braucht eine sichtbare Reaktion (Button gedrückt, Ladeanzeige, Erfolgsmeldung).
- **Progressive Disclosure:** Zeige nur, was gerade gebraucht wird; Details später/aufklappbar.
- **Formulare:** klare Labels, sinnvolle Reihenfolge, Fehler direkt am Feld (Kapitel 7).
- **Modale Dialoge:** für Bestätigungen/Fokusaktionen – sparsam einsetzen.
- **Leere Zustände (Empty States):** „Noch keine Buchungen – jetzt Termin suchen."

---

## 3.5 Wireframes, Mockups & Prototypen

Entwürfe unterscheiden sich im **Detailgrad (Fidelity)**:

| Artefakt | Detailgrad | Zweck |
|---|---|---|
| **Wireframe** | niedrig (grau, Kästen) | Struktur & Anordnung klären, schnell & billig |
| **Mockup** | mittel–hoch (Farben, Typo) | Aussehen final abstimmen |
| **Prototyp** | interaktiv (klickbar) | Abläufe testen, Nutzer-Feedback einholen |

!!! info "Erst grob, dann fein"
    Starte mit **Wireframes** (Papier oder Tool). Diskutiere Struktur, bevor du Zeit in Farben investierst. Änderungen sind früh billig und spät teuer.

---

## 3.6 Gestaltungsgrundlagen

Einige zeitlose Prinzipien für klares Design:

- **Visuelle Hierarchie:** Wichtiges größer/kräftiger; das Auge wird geführt.
- **Nähe & Gruppierung:** Zusammengehöriges steht zusammen (Gestaltgesetze).
- **Konsistenz:** gleiche Dinge sehen gleich aus und verhalten sich gleich.
- **Weißraum:** Abstände schaffen Ruhe und Lesbarkeit.
- **Wiedererkennung statt Erinnerung:** Optionen sichtbar machen, statt Nutzer raten zu lassen.

!!! note "Ausblick"
    Ein gutes UX-Konzept ist die Grundlage für barrierefreie Gestaltung (Kapitel 4) und die technische Umsetzung mit HTML/CSS (Kapitel 5).

---

## Kurzübungen

{{ task(file="tasks/tag3_01.yaml") }}

{{ task(file="tasks/tag3_02.yaml") }}

{{ task(file="tasks/tag3_03.yaml") }}

---

## Workshop

{{ task(file="tasks/workshop_k3.yaml") }}
