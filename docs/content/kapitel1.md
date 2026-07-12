# Kapitel 1 – Anforderungen & Qualitätsziele

<div class="kurs-progress">
  <div class="step active"></div>
  <div class="step"></div>
  <div class="step"></div>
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

- Wie du **Anforderungen an Benutzerschnittstellen** systematisch ermittelst (Zielgruppen, Aufgaben, Endgeräte)
- Den Unterschied zwischen **funktionalen** und **nicht-funktionalen Anforderungen (NFA)**
- Wie du aus Anforderungen konkrete **Qualitätsziele** ableitest: **Usability, Performance, Sicherheit, Barrierefreiheit**
- Wie du Qualitätsziele **messbar** machst (Akzeptanzkriterien) statt nur „schön und schnell" zu fordern
</div>

---

## So gehst du vor

1. Lies die Kapitelinhalte und verstehe, **wer** die Schnittstelle nutzt, **wofür** und **womit**.
2. Bearbeite die **Kurzübungen** der Reihe nach – von Grundlagen bis Experte.
3. Arbeite die **Workshop-Aufgabe** durch. Sie führt die Einzelteile zu einem vollständigen Anforderungsdokument zusammen.

---

## 1.1 Warum überhaupt Anforderungen?

Eine Benutzerschnittstelle (User Interface, UI) ist nie „für alle gleich gut". Was für einen Poweruser effizient ist, überfordert Einsteiger. Was auf dem Desktop funktioniert, ist auf dem Smartphone unbrauchbar. Deshalb steht am Anfang jedes UI-Projekts die **Anforderungsermittlung**: Erst wenn du weißt, *für wen*, *wofür* und *unter welchen Bedingungen* du entwickelst, kannst du sinnvolle Designentscheidungen treffen.

```mermaid
flowchart LR
    A([Zielgruppen]) --> D[Anforderungen]
    B([Aufgaben / Kontext]) --> D
    C([Endgeräte / Umgebung]) --> D
    D --> E([Qualitätsziele / NFA])
    E --> F([UI/UX-Design])
```

!!! info "Merksatz"
    Anforderungen beantworten **WER**, **WAS**, **WOMIT** und **WIE GUT**. Ohne diese vier Antworten baust du ins Blaue.

---

## 1.2 Zielgruppen ermitteln

Die **Zielgruppe** bestimmt Sprache, Komplexität, Gestaltung und Bedienlogik. Ein bewährtes Werkzeug ist die **Persona**: eine erfundene, aber realistische Beispielperson, die eine echte Nutzergruppe repräsentiert.

**Eine Persona beschreibt typischerweise:**

| Merkmal | Beispiel |
|---|---|
| Name / Rolle | „Sabine, 47, Sachbearbeiterin" |
| Ziele | Anträge schnell und fehlerfrei erfassen |
| Vorwissen / IT-Affinität | Nutzt Office täglich, meidet „Technikbasteln" |
| Kontext | Großraumbüro, Desktop-PC, häufige Unterbrechungen |
| Frust / Hürden | Kleine Schrift, unklare Fehlermeldungen |

!!! tip "Mehrere Zielgruppen bewusst unterscheiden"
    Oft gibt es mehrere Zielgruppen (z. B. **Endnutzer**, **Admins**, **Support**). Priorisiere sie – nicht jede Gruppe kann gleich stark bedient werden.

---

## 1.3 Aufgaben & Nutzungskontext

Neben *wer* zählt vor allem *was* die Nutzenden erreichen wollen. Beschreibe **Aufgaben** (Tasks) und **Anwendungsfälle** (Use Cases) aus Nutzersicht – nicht aus Systemsicht.

- **Schlecht (Systemsicht):** „Das System speichert einen Datensatz in der Tabelle `kunden`."
- **Gut (Nutzersicht):** „Als Sachbearbeiterin möchte ich einen neuen Kunden anlegen, um seinen Auftrag zu erfassen."

Diese Form („Als \<Rolle\> möchte ich \<Ziel\>, um \<Nutzen\>") nennt man **User Story**. Achte auch auf den **Nutzungskontext**: Wird die Aufgabe unter Zeitdruck, mobil, mit Handschuhen, bei Lärm erledigt?

---

## 1.4 Endgeräte & Nutzungsumgebung

Das **Endgerät** entscheidet über Bildschirmgröße, Eingabeart (Maus, Touch, Tastatur), Rechenleistung und Netzqualität.

| Endgerät / Kontext | Konsequenz für die UI |
|---|---|
| Smartphone (Touch, klein) | Große Tap-Ziele, wenig gleichzeitige Inhalte, Daumen-Bedienung |
| Desktop (Maus + Tastatur) | Dichte Layouts, Tastaturkürzel, Hover möglich |
| Tablet | Misch-Bedienung, Hoch-/Querformat |
| Langsames Mobilnetz | Kleine Datenmengen, Offline-Fähigkeit, Ladeanzeigen |
| Barrierefreie Nutzung | Screenreader, Tastaturbedienung, Vergrößerung |

!!! info "Mobile First"
    Viele Teams entwerfen **zuerst für das kleinste Gerät** und erweitern dann. So bleibt der Fokus auf dem Wesentlichen.

---

## 1.5 Funktionale vs. nicht-funktionale Anforderungen

```mermaid
flowchart TD
    A[Anforderungen] --> B[Funktionale Anforderungen<br/>WAS das System tut]
    A --> C[Nicht-funktionale Anforderungen NFA<br/>WIE GUT es das tut]
```

- **Funktionale Anforderung (FA):** *was* das System können muss.
  → „Nutzer können sich mit E-Mail und Passwort anmelden."
- **Nicht-funktionale Anforderung (NFA):** *wie gut* / unter welchen Qualitätsbedingungen.
  → „Die Anmeldeseite lädt in unter 2 Sekunden bei 3G."

NFA werden gern vergessen – dabei entscheiden gerade sie über die wahrgenommene Qualität.

---

## 1.6 Qualitätsziele ableiten

Aus den NFA leitest du konkrete **Qualitätsziele** ab. Für Benutzerschnittstellen sind vier besonders wichtig:

| Qualitätsziel | Frage | Beispiel für ein **messbares** Ziel |
|---|---|---|
| **Usability** | Ist es leicht & effizient bedienbar? | „90 % neuer Nutzer legen ohne Hilfe in < 3 Min. einen Auftrag an." |
| **Performance** | Ist es schnell genug? | „Seite ist in < 2 s interaktiv (LCP < 2,5 s)." |
| **Sicherheit** | Sind Daten & Eingaben geschützt? | „Alle Eingaben serverseitig validiert, kein XSS/SQL-Injection möglich." |
| **Barrierefreiheit** | Können alle es nutzen? | „Erfüllt WCAG 2.1 Level AA, komplett per Tastatur bedienbar." |

!!! warning "Qualitätsziele müssen messbar sein"
    „Die App soll schnell und benutzerfreundlich sein" ist **kein** Ziel, sondern ein Wunsch. Ein Ziel hat ein **Kriterium** (Zahl, Standard, Testbedingung), an dem man Erfolg oder Misserfolg **prüfen** kann. Diese Kriterien werden später zu deinen **Akzeptanzkriterien** (siehe Kapitel 10).

---

## 1.7 Vom Ziel zum Akzeptanzkriterium

Ein gutes Akzeptanzkriterium ist nach dem **SMART**-Prinzip formuliert: **S**pezifisch, **M**essbar, **A**ttraktiv/akzeptiert, **R**ealistisch, **T**erminiert.

!!! example "Beispiel"
    **Anforderung:** „Das Kontaktformular soll gut nutzbar sein."

    **Als Qualitätsziel + Akzeptanzkriterium:**

    - *Usability:* Bei einem Test mit 5 Personen kann jede das Formular ohne Rückfrage in < 60 s korrekt absenden.
    - *Barrierefreiheit:* Das Formular ist vollständig per Tastatur bedienbar; jedes Feld hat ein verknüpftes `<label>`.
    - *Sicherheit:* Alle Felder werden client- **und** serverseitig validiert.

---

## Kurzübungen

{{ task(file="tasks/tag1_01.yaml") }}

{{ task(file="tasks/tag1_02.yaml") }}

{{ task(file="tasks/tag1_03.yaml") }}

---

## Workshop

{{ task(file="tasks/workshop_k1.yaml") }}
