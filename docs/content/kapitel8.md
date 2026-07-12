# Kapitel 8 – Datenanbindung & APIs

<div class="kurs-progress">
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step active"></div>
  <div class="step"></div>
  <div class="step"></div>
</div>

<div class="lernziele" markdown>
<h3>Was du in diesem Kapitel lernst</h3>

- Wie eine Weblösung in **Schichten** (Frontend, Backend, Datenbank) aufgebaut ist
- Wie du Daten aus einem **SQL-Backend** liest und schreibst
- Wie du Datenzugriffe über eine **API-Schnittstelle** kapselst (REST, JSON, `fetch`)
- Wie du dich vor **SQL-Injection** und **XSS** schützt: **Eingabevalidierung** & **Ausgabe-Escaping**
</div>

---

## So gehst du vor

1. Lies die Inhalte und verfolge den Weg der Daten vom Browser bis zur Datenbank.
2. Bearbeite die **Kurzübungen** der Reihe nach.
3. Arbeite den **Workshop** durch – dort bindet ihr euer Projekt an echte Daten an.

---

## 8.1 Schichten einer Weblösung

```mermaid
flowchart LR
    A([Browser / Frontend]) -->|HTTP + JSON| B([Backend / API])
    B -->|SQL| C[(Datenbank)]
    C --> B --> A
```

- **Frontend:** Darstellung & Interaktion (Kapitel 5–7).
- **Backend/API:** Geschäftslogik, Validierung, Vermittlung zur Datenbank.
- **Datenbank:** dauerhafte Speicherung (z. B. MySQL, PostgreSQL).

Diese Trennung ist ein Beispiel für **Entkopplung** (Kapitel 9): Jede Schicht kann unabhängig getauscht werden.

---

## 8.2 SQL-Backend: Daten lesen & schreiben

**SQL** ist die Sprache relationaler Datenbanken. Die vier Grundoperationen heißen **CRUD**:

| CRUD | SQL | Zweck |
|---|---|---|
| Create | `INSERT` | anlegen |
| Read | `SELECT` | lesen |
| Update | `UPDATE` | ändern |
| Delete | `DELETE` | löschen |

```sql
SELECT id, arzt, zeitpunkt
FROM termine
WHERE frei = 1
ORDER BY zeitpunkt;
```

!!! danger "Niemals Nutzereingaben direkt in SQL kleben"
    Das folgende ist eine **SQL-Injection-Lücke**:

    ```php
    // GEFÄHRLICH – niemals so!
    $sql = "SELECT * FROM nutzer WHERE name = '" . $_POST['name'] . "'";
    ```

    Gibt jemand `' OR '1'='1` ein, verändert er die Abfrage. Lösung: **Prepared Statements** (8.3).

---

## 8.3 Sichere Datenbankzugriffe: Prepared Statements

Bei **Prepared Statements** werden Daten getrennt vom SQL-Befehl übergeben – der Wert kann die Abfrage nicht mehr verändern.

```php
<?php
// PDO – sicher durch Platzhalter
$stmt = $pdo->prepare(
    "SELECT * FROM nutzer WHERE name = :name"
);
$stmt->execute(['name' => $_POST['name']]);
$nutzer = $stmt->fetchAll();
```

!!! success "Regel"
    **Alle** dynamischen Werte gehören als **Parameter/Platzhalter** in die Abfrage – nie per String-Verkettung. Das ist der wirksamste Schutz gegen SQL-Injection.

---

## 8.4 API-Schnittstellen (REST)

Eine **REST-API** stellt Daten über HTTP-Endpunkte bereit. Frontend und Backend tauschen meist **JSON** aus.

| HTTP-Methode | Bedeutung | Beispiel |
|---|---|---|
| `GET` | lesen | `GET /api/termine` |
| `POST` | anlegen | `POST /api/termine` |
| `PUT`/`PATCH` | ändern | `PATCH /api/termine/42` |
| `DELETE` | löschen | `DELETE /api/termine/42` |

Beispiel-Antwort (JSON):

```json
[
  { "id": 1, "arzt": "Dr. Meyer", "zeitpunkt": "2026-07-13T09:00" },
  { "id": 2, "arzt": "Dr. Klein", "zeitpunkt": "2026-07-13T10:30" }
]
```

**Datenabruf im Frontend mit `fetch`:**

```js
async function ladeTermine() {
  try {
    const res = await fetch("/api/termine");
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    const termine = await res.json();
    zeigeTermine(termine);
  } catch (fehler) {
    setzeZustand("error", "Termine konnten nicht geladen werden.");
  }
}
```

!!! info "Datenzugriff kapseln"
    Lege den Datenzugriff in **eigene Funktionen/Module** (z. B. `terminApi.js` oder eine Repository-Klasse im Backend). So bleibt die Oberfläche frei von SQL/HTTP-Details – gut für Wartung und Tests (Kapitel 9 & 10).

---

## 8.5 Sicherheit: Validierung & Escaping

Zwei Angriffe musst du kennen und aktiv verhindern:

| Angriff | Was passiert | Schutz |
|---|---|---|
| **SQL-Injection** | Eingaben verändern die DB-Abfrage | **Prepared Statements** (8.3) |
| **XSS** (Cross-Site-Scripting) | fremder Code läuft im Browser anderer Nutzer | **Ausgabe-Escaping** |

**Ausgabe-Escaping** heißt: Bevor Nutzerdaten in HTML ausgegeben werden, werden Sonderzeichen entschärft.

```php
<?php
// Ausgabe in HTML immer escapen
echo htmlspecialchars($name, ENT_QUOTES, 'UTF-8');
```

```js
// Im JS: textContent statt innerHTML nutzen
element.textContent = kommentar; // sicher
```

!!! danger "Die zwei goldenen Regeln"
    1. **Eingabe validieren** – erlaube nur, was erlaubt ist (Whitelist statt Blacklist).
    2. **Ausgabe escapen** – kontextgerecht (HTML, Attribut, URL, SQL-Parameter).

    Zusätzlich: nur **HTTPS**, Passwörter **hashen** (z. B. `password_hash()`), Rechte serverseitig prüfen (Kapitel 2).

---

## Kurzübungen

{{ task(file="tasks/tag8_01.yaml") }}

{{ task(file="tasks/tag8_02.yaml") }}

{{ task(file="tasks/tag8_03.yaml") }}

---

## Workshop

{{ task(file="tasks/workshop_k8.yaml") }}
