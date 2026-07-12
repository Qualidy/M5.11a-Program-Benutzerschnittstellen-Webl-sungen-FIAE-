# Kapitel 9 – Architekturprinzipien & Dokumentation

<div class="kurs-progress">
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step active"></div>
  <div class="step"></div>
</div>

<div class="lernziele" markdown>
<h3>Was du in diesem Kapitel lernst</h3>

- Warum **Architekturprinzipien** guten Code langfristig wartbar machen
- Die Prinzipien **Modularität, Entkopplung, Abstraktion, Einfachheit, Vollständigkeit, Parallelität**
- Wie sich diese Prinzipien konkret in einer Weblösung zeigen
- Wie du **Designentscheidungen dokumentierst** (z. B. mit Architecture Decision Records, ADR)
</div>

---

## So gehst du vor

1. Lies die Inhalte und verbinde jedes Prinzip mit einem Beispiel aus deinem Projekt.
2. Bearbeite die **Kurzübungen** der Reihe nach.
3. Arbeite den **Workshop** durch – dort dokumentiert ihr eure Architektur und Entscheidungen.

---

## 9.1 Warum Architekturprinzipien?

Ein Projekt wächst. Ohne Struktur wird aus Code schnell ein „großer Matschklumpen" (Big Ball of Mud): Alles hängt mit allem zusammen, jede Änderung bricht etwas anderes. **Architekturprinzipien** helfen, Software so zu strukturieren, dass sie **verständlich, änderbar und testbar** bleibt.

!!! info "Roter Faden"
    Viele Prinzipien kennst du schon aus früheren Kapiteln: die Schichten (K8), gekapselter Datenzugriff (K8), kleine Funktionen (K6), Trennung von Struktur/Gestaltung (K5). Hier bekommen sie Namen und System.

---

## 9.2 Die sechs Prinzipien

| Prinzip | Kurz | Beispiel in einer Weblösung |
|---|---|---|
| **Modularität** | System in klar abgegrenzte Bausteine teilen | UI-Komponenten, `terminApi.js`, Validierungsmodul |
| **Entkopplung** | Bausteine möglichst unabhängig, über Schnittstellen verbunden | Frontend kennt nur die API, nicht die DB |
| **Abstraktion** | Details hinter einer einfachen Schnittstelle verbergen | `ladeTermine()` statt überall `fetch`-Details |
| **Einfachheit** | so einfach wie möglich, keine unnötige Komplexität (KISS) | keine Bibliothek für 3 Zeilen Code |
| **Vollständigkeit** | alle nötigen Fälle abdecken (auch Fehler/Leer) | Zustände Laden/Erfolg/Fehler/Leer (K6) |
| **Parallelität** | Unabhängiges kann gleichzeitig ablaufen/entwickelt werden | Team baut Frontend & Backend parallel dank klarer API |

!!! tip "Merkhilfe"
    **Modularität + Entkopplung + Abstraktion** = „teile in Bausteine, halte sie unabhängig, verstecke die Details." **Einfachheit + Vollständigkeit** = „so einfach wie möglich, aber vollständig." **Parallelität** = „klare Schnittstellen ermöglichen gleichzeitiges Arbeiten."

---

## 9.3 Prinzipien im Frontend

```mermaid
flowchart TD
    A[UI-Komponenten<br/>Darstellung] --> B[Services / API-Modul<br/>Datenzugriff]
    B --> C[Backend-API]
    A -.nutzt nur.-> B
```

- **Trennung der Zuständigkeiten (Separation of Concerns):** Darstellung, Logik und Datenzugriff sind getrennt.
- **Wiederverwendbare Komponenten:** ein `card`- oder `button`-Baustein statt Copy-Paste.
- **Eine Quelle der Wahrheit (Single Source of Truth):** der Zustand liegt an einer Stelle, nicht mehrfach kopiert.
- **DRY (Don't Repeat Yourself):** gemeinsame Logik in eine Funktion.

!!! warning "Balance halten"
    Prinzipien können sich widersprechen. Extreme Modularität kann die **Einfachheit** verletzen (zu viele winzige Teile). Gute Architektur ist **Abwägung** – und genau diese Abwägung dokumentierst du.

---

## 9.4 Designentscheidungen dokumentieren

Warum habt ihr euch für Ansatz A und gegen B entschieden? In sechs Monaten weiß das niemand mehr – **außer** ihr habt es festgehalten. Ein bewährtes Format ist das **Architecture Decision Record (ADR)**: ein kurzes Dokument pro wichtiger Entscheidung.

```markdown
# ADR 001: Datenaustausch über REST-API mit JSON

## Status
Akzeptiert (2026-07-12)

## Kontext
Frontend und Backend werden getrennt entwickelt und müssen Termindaten austauschen.

## Entscheidung
Wir nutzen eine REST-API mit JSON über HTTPS.

## Alternativen
- Server-seitig gerendertes HTML (verworfen: erschwert parallele Entwicklung)
- GraphQL (verworfen: zu komplex für den kleinen Umfang → Einfachheit)

## Konsequenzen
+ Frontend & Backend parallel entwickelbar (Parallelität, Entkopplung)
+ API auch für andere Clients nutzbar
- Zusätzliche Validierung auf beiden Seiten nötig
```

!!! success "Gute Doku-Regeln"
    - **Warum**, nicht nur **was** (das „Was" steht im Code).
    - Kurz und auffindbar (im Repo, z. B. Ordner `docs/adr/`).
    - Bei jeder wichtigen Abwägung ein Eintrag – nicht für Trivialitäten.

---

## 9.5 Beispiel: Architektur des Projekts

```mermaid
flowchart LR
    subgraph Client
      UI[UI-Komponenten] --> API[terminApi.js]
    end
    subgraph Server
      C[Controller/Route] --> V[Validierung]
      V --> R[Repository]
      R --> DB[(termine)]
    end
    API -->|HTTP JSON| C
```

Jeder Baustein hat **eine** Aufgabe, Verbindungen laufen über klare Schnittstellen. So bleibt das System testbar (Kapitel 10) und erweiterbar.

---

## Kurzübungen

{{ task(file="tasks/tag9_01.yaml") }}

{{ task(file="tasks/tag9_02.yaml") }}

{{ task(file="tasks/tag9_03.yaml") }}

---

## Workshop

{{ task(file="tasks/workshop_k9.yaml") }}
