# Kapitel 7 – Formulare & Validierung

<div class="kurs-progress">
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step active"></div>
  <div class="step"></div>
  <div class="step"></div>
  <div class="step"></div>
</div>

<div class="lernziele" markdown>
<h3>Was du in diesem Kapitel lernst</h3>

- Wie du **barrierefreie Formulare** mit `<form>`, `<label>` und passenden `input`-Typen baust
- **Client-seitige Validierung** mit HTML5 und JavaScript (Sofort-Feedback)
- **Server-seitige Validierung** (mit PHP) – und warum sie **unverzichtbar** ist
- Wie du **Fehler- und Erfolgszustände** verständlich anzeigst
</div>

---

## So gehst du vor

1. Lies die Inhalte und baue ein kleines Formular selbst nach.
2. Bearbeite die **Kurzübungen** der Reihe nach.
3. Arbeite den **Workshop** durch – dort entsteht das validierte Buchungsformular eures Projekts.

---

## 7.1 Formular-Grundlagen

```html
<form action="/buchung.php" method="post">
  <label for="name">Name</label>
  <input id="name" name="name" type="text" required>

  <label for="email">E-Mail</label>
  <input id="email" name="email" type="email" required>

  <button type="submit">Termin buchen</button>
</form>
```

- **`<label for="...">`** gehört zu jedem Feld (Barrierefreiheit, Klickfläche) – die `for`-ID zeigt auf das `id` des Feldes.
- **`name`** ist der Schlüssel, unter dem der Wert beim Server ankommt.
- **`method`**: `get` (Daten in der URL, für Suchen) vs. `post` (Daten im Body, für Änderungen/sensible Daten).

**Passende `input`-Typen** verbessern Usability & mobile Tastaturen:

| Typ | Zweck |
|---|---|
| `text`, `email`, `tel`, `url` | Text/spezielle Formate |
| `number`, `date`, `time` | Zahlen, Datum, Uhrzeit |
| `password` | verdeckte Eingabe |
| `checkbox`, `radio`, `select` | Auswahl |

---

## 7.2 Client-seitige Validierung

Der Browser kann viel automatisch prüfen – das gibt **schnelles Feedback**:

```html
<input
  id="email"
  name="email"
  type="email"
  required
  maxlength="120"
  autocomplete="email">

<input
  id="plz"
  name="plz"
  type="text"
  inputmode="numeric"
  pattern="\d{5}"
  title="Bitte 5 Ziffern eingeben">
```

Ergänzend mit JavaScript für individuelle Regeln und schönere Meldungen:

```js
const form = document.querySelector("#buchung");
form.addEventListener("submit", (e) => {
  if (!form.checkValidity()) {
    e.preventDefault();
    zeigeFehler(form);
  }
});
```

!!! warning "Client-Validierung ist nur Komfort"
    Sie verbessert die UX, ist aber **kein Schutz**: Ein Angreifer kann sie umgehen (DevTools, direkter Request). Die **verbindliche** Prüfung passiert auf dem Server (siehe Kapitel 2).

---

## 7.3 Server-seitige Validierung (PHP)

Auf dem Server wird **jede** Eingabe erneut geprüft – hier entscheidet sich, was gespeichert wird.

```php
<?php
$fehler = [];

$name  = trim($_POST['name'] ?? '');
$email = trim($_POST['email'] ?? '');

if ($name === '') {
    $fehler['name'] = 'Bitte gib deinen Namen an.';
}
if (!filter_var($email, FILTER_VALIDATE_EMAIL)) {
    $fehler['email'] = 'Bitte gib eine gültige E-Mail-Adresse an.';
}

if (empty($fehler)) {
    // Eingaben sind gültig -> weiterverarbeiten (Kapitel 8)
    // ...
} else {
    // Formular erneut mit Fehlermeldungen anzeigen
}
```

!!! danger "Nie dem Client vertrauen"
    „**Never trust user input.**" Alles, was von außen kommt (`$_POST`, `$_GET`, URLs, APIs), ist potenziell manipuliert. Serverseitig **validieren** (ist der Wert erlaubt?) und beim Ausgeben **escapen** (Kapitel 8).

---

## 7.4 Fehler- & Erfolgszustände anzeigen

Gute Formulare führen den Nutzer freundlich durch Fehler:

- Fehlermeldung **direkt am Feld**, nicht nur als Sammelmeldung oben.
- Klartext statt Codes: „Bitte gib eine gültige E-Mail an."
- Für Screenreader verknüpfen: `aria-describedby` auf die Fehlermeldung, `aria-invalid="true"`.
- Nicht nur Farbe nutzen (Kapitel 4): Text/Icon ergänzen.

```html
<label for="email">E-Mail</label>
<input id="email" name="email" type="email"
       aria-invalid="true" aria-describedby="email-fehler">
<p id="email-fehler" class="feld-fehler">Bitte gib eine gültige E-Mail-Adresse an.</p>
```

Bei Erfolg: klare Bestätigung („Dein Termin am 12.07. um 09:00 ist gebucht.") und ggf. nächste Schritte.

---

## 7.5 Zusammenspiel Client + Server

```mermaid
flowchart LR
    A[Nutzer füllt Formular] --> B{Client-Validierung}
    B -- ok --> C[Absenden]
    B -- Fehler --> A
    C --> D{Server-Validierung}
    D -- ok --> E[Speichern & Erfolg]
    D -- Fehler --> F[Formular mit Fehlern zurück]
    F --> A
```

**Beide** Ebenen sind nötig: Client für schnelles Feedback, Server für Verbindlichkeit und Sicherheit.

!!! note "Optional ohne PHP"
    Wenn kein PHP genutzt wird, übernimmt die serverseitige Validierung ein anderes Backend (z. B. Node, eine API aus Kapitel 8). Das **Prinzip** bleibt identisch.

---

## Kurzübungen

{{ task(file="tasks/tag7_01.yaml") }}

{{ task(file="tasks/tag7_02.yaml") }}

{{ task(file="tasks/tag7_03.yaml") }}

---

## Workshop

{{ task(file="tasks/workshop_k7.yaml") }}
