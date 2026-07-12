# Kapitel 6 – JavaScript & Interaktivität

<div class="kurs-progress">
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step active"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
</div>

<div class="lernziele" markdown>
<h3>Was du in diesem Kapitel lernst</h3>

- Welche Rolle **JavaScript** im Browser spielt und wie du es einbindest
- Wie du das **DOM** ausliest und veränderst
- Wie du auf **Events** (Klick, Eingabe, Absenden) reagierst
- Wie du **Zustands- und Fehleranzeigen** umsetzt (Laden, Erfolg, Fehler, Leer)
</div>

---

## So gehst du vor

1. Lies die Inhalte und probiere die Snippets in den Browser-DevTools (Konsole) aus.
2. Bearbeite die **Kurzübungen** der Reihe nach.
3. Arbeite den **Workshop** durch – dort haucht ihr eurem Prototyp Leben ein.

---

## 6.1 Wozu JavaScript?

HTML liefert Struktur, CSS das Aussehen – **JavaScript (JS)** macht die Seite **interaktiv**: auf Klicks reagieren, Inhalte nachladen, Eingaben prüfen, Elemente ein-/ausblenden.

```html
<!-- Am Ende des body, damit das HTML zuerst geladen ist -->
<script src="app.js" defer></script>
```

!!! tip "`defer` nutzen"
    Mit `defer` wird das Skript geladen, ohne das Rendern zu blockieren, und erst nach dem Aufbau des HTML ausgeführt. Gut für Performance (Kapitel 1) und weniger Fehler beim DOM-Zugriff.

---

## 6.2 Sprach-Grundlagen (Kurzüberblick)

```js
const name = "Ada";      // konstant
let zaehler = 0;          // veränderbar
function begruesse(wer) {
  return `Hallo ${wer}!`;
}
console.log(begruesse(name));
```

- `const` bevorzugen, `let` nur wenn Neuzuweisung nötig, **kein** `var`.
- Vergleiche mit `===` (strikt), nicht `==`.
- Bedingungen `if/else`, Schleifen `for`/`for...of`, Arrays & Objekte.

---

## 6.3 Das DOM auslesen & verändern

Das **DOM** (Document Object Model) ist die Baumdarstellung der Seite, die JS ansprechen kann.

```js
// Elemente finden
const btn = document.querySelector("#buchen");
const liste = document.querySelector(".termine");

// Inhalt/Attribute ändern
btn.textContent = "Wird gebucht …";
btn.disabled = true;

// Klassen umschalten
liste.classList.add("is-loading");
liste.classList.toggle("open");

// Element erstellen und einfügen
const li = document.createElement("li");
li.textContent = "09:00 Uhr";
liste.appendChild(li);
```

!!! danger "Sicherheit: `textContent` vs. `innerHTML`"
    Nutze `textContent`, wenn du Text einfügst. `innerHTML` mit Nutzerdaten kann **XSS**-Lücken öffnen (siehe Kapitel 8). Bei `innerHTML` immer escapen!

---

## 6.4 Events & Event-Handling

Auf Ereignisse reagierst du mit `addEventListener`.

```js
const form = document.querySelector("#terminForm");

form.addEventListener("submit", (event) => {
  event.preventDefault();      // Standard-Neuladen verhindern
  const zeit = form.zeit.value;
  console.log("Gebucht:", zeit);
});

document.querySelector("#suche").addEventListener("input", (e) => {
  filtern(e.target.value);     // reagiert bei jeder Eingabe
});
```

Häufige Events: `click`, `submit`, `input`, `change`, `keydown`.

!!! info "Barrierefreiheit"
    Reagiere auf **Tastatur-Events** mit, nicht nur auf `click`. Wenn du echte `<button>`/`<a>` nutzt (Kapitel 4/5), bekommst du Enter/Space automatisch.

---

## 6.5 Zustände & Fehleranzeigen

Eine gute UI zeigt dem Nutzer **immer**, in welchem Zustand sie ist. Typische UI-Zustände:

```mermaid
stateDiagram-v2
    [*] --> Leer
    Leer --> Laden: Daten anfordern
    Laden --> Erfolg: Daten da
    Laden --> Fehler: Fehler
    Fehler --> Laden: Erneut versuchen
```

| Zustand | Was der Nutzer sieht |
|---|---|
| **Leer (empty)** | „Noch keine Termine – jetzt suchen" |
| **Laden (loading)** | Spinner / „Wird geladen …", Button deaktiviert |
| **Erfolg (success)** | Ergebnis + Bestätigung |
| **Fehler (error)** | verständliche Meldung + „Erneut versuchen" |

```js
function setzeZustand(zustand, nachricht = "") {
  const box = document.querySelector("#status");
  box.className = `status status--${zustand}`;
  box.textContent = nachricht;
}

setzeZustand("loading", "Freie Termine werden geladen …");
```

!!! warning "Fehlermeldungen für Menschen"
    „Error 500" hilft niemandem. Schreibe: „Die Termine konnten gerade nicht geladen werden. Bitte versuche es erneut." – klar, freundlich, mit Handlungsoption.

---

## 6.6 Gute Praxis

- **Trennung:** Logik in `.js`-Dateien, keine `onclick`-Attribute im HTML.
- **Progressive Enhancement:** Grundfunktion sollte auch ohne JS/mit Fehlern nicht komplett brechen.
- **Kleine Funktionen** mit klarer Aufgabe (führt zu Kapitel 9: Modularität).
- **Fehler abfangen:** `try/catch` bei riskanten Operationen, Nutzer informieren.

---

## Kurzübungen

{{ task(file="tasks/tag6_01.yaml") }}

{{ task(file="tasks/tag6_02.yaml") }}

{{ task(file="tasks/tag6_03.yaml") }}

---

## Workshop

{{ task(file="tasks/workshop_k6.yaml") }}
