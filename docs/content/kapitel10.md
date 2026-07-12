# Kapitel 10 – Testen, Dokumentation & Übergabe

<div class="kurs-progress">
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step done"></div>
  <div class="step active"></div>
</div>

<div class="lernziele" markdown>
<h3>Was du in diesem Kapitel lernst</h3>

- Wie du Tests planst und durchführst: **Unit-, Integrations- und E2E-Tests**
- Wie du **Responsiveness, Cross-Browser-Kompatibilität** und **Performance** prüfst
- Wie du Ergebnisse gegen die **Akzeptanzkriterien** (aus Kapitel 1) auswertest
- Wie du **Betriebs- und Nutzerdokumentation** erstellst und die **Übergabe/Abnahme** vorbereitest
</div>

---

## So gehst du vor

1. Lies die Inhalte und verbinde sie mit deinem Projekt aus den vorigen Kapiteln.
2. Bearbeite die **Kurzübungen** der Reihe nach.
3. Arbeite den **Workshop** durch – er ist der **Abschluss** eures Projekts: testen, dokumentieren, übergeben.

---

## 10.1 Warum & was testen?

Tests geben Sicherheit, dass die Anwendung das tut, was sie soll – auch nach Änderungen. Man unterscheidet Teststufen, oft als **Testpyramide** dargestellt:

```mermaid
flowchart TD
    E[E2E-Tests<br/>wenige, langsam, realistisch] 
    I[Integrationstests<br/>mittel]
    U[Unit-Tests<br/>viele, schnell, isoliert]
    E --- I --- U
```

| Teststufe | Prüft | Beispiel |
|---|---|---|
| **Unit** | einzelne Funktion isoliert | Validierungsfunktion für E-Mail |
| **Integration** | Zusammenspiel mehrerer Teile | Formular → API → DB |
| **E2E** (End-to-End) | ganzer Ablauf aus Nutzersicht | „Termin buchen" im echten Browser |

!!! tip "Viele kleine, wenige große"
    Setze auf **viele schnelle Unit-Tests** und **wenige** langsame E2E-Tests. So bekommst du schnelles Feedback und trotzdem Absicherung der wichtigen Abläufe.

---

## 10.2 Responsiveness & Cross-Browser

- **Responsiveness:** Layout auf verschiedenen Breiten testen (Handy, Tablet, Desktop) – DevTools-Gerätemodus, echte Geräte.
- **Cross-Browser/Kompatibilität:** in mehreren Browsern prüfen (Chrome, Firefox, Safari, Edge) und ggf. auf verschiedenen Betriebssystemen.
- **Kein horizontales Scrollen**, Tap-Ziele groß genug, Inhalte lesbar (siehe Kapitel 1 & 5).

!!! example "Mini-Testmatrix"
    | | Chrome | Firefox | Safari (iOS) |
    |---|---|---|---|
    | Startseite | ✅ | ✅ | ⬜ |
    | Termin buchen | ✅ | ⬜ | ⬜ |

    So behältst du den Überblick, was schon getestet ist.

---

## 10.3 Performance-Checks

Prüfe messbar, ob deine Performance-Ziele (Kapitel 1) erreicht sind – z. B. mit **Lighthouse** (in den Chrome-DevTools) oder WebPageTest.

- **Kennzahlen:** Ladezeit, Largest Contentful Paint (LCP), Total Blocking Time, Bildgrößen.
- **Typische Hebel:** Bilder komprimieren, weniger/blockierendes JS, Caching, `defer` (Kapitel 6).

---

## 10.4 Auswerten gegen Akzeptanzkriterien

Jetzt schließt sich der Kreis zu **Kapitel 1**: Ihr habt Qualitätsziele und **Akzeptanzkriterien** definiert. Beim Testen prüft ihr **jedes** Kriterium und dokumentiert das Ergebnis.

| Akzeptanzkriterium | Methode | Ergebnis |
|---|---|---|
| LCP < 2,5 s (3G) | Lighthouse | ✅ 2,1 s |
| komplett tastaturbedienbar | manueller Test | ✅ |
| Server validiert alle Eingaben | Code-Review + Angriffstest | ✅ |
| 5 Testpersonen buchen in < 3 Min. | Usability-Test | ⚠️ 1 Person > 3 Min. |

!!! success "„Fertig" heißt: Kriterien erfüllt"
    Ein Feature ist nicht fertig, wenn es „läuft", sondern wenn seine **Akzeptanzkriterien nachweislich erfüllt** sind. Offene Punkte werden dokumentiert und nachgebessert.

---

## 10.5 Betriebs- & Nutzerdokumentation

Zur Übergabe gehört Dokumentation für **zwei Zielgruppen**:

**Betriebsorientiert (technisch):**

- **README:** Was ist das Projekt, wie startet man es?
- **Installation/Setup:** Voraussetzungen, Abhängigkeiten, Konfiguration (z. B. `.env`).
- **Deploy-Hinweise:** wie kommt es auf den Server?

```markdown
## Installation
1. Repository klonen
2. Abhängigkeiten installieren: `npm install`
3. `.env` aus `.env.example` erstellen und ausfüllen
4. Datenbank einrichten: `db/schema.sql` importieren
5. Starten: `npm start` → http://localhost:3000
```

**Nutzerorientiert:**

- **Nutzerhilfe/Anleitung:** Wie buche ich einen Termin? (Schritt für Schritt, ggf. mit Screenshots)
- **FAQ:** häufige Fragen und Lösungen.

!!! info "Gute Doku ist Teil des Produkts"
    Ohne verständliche Doku ist selbst gute Software schwer nutzbar und wartbar. Schreibe für Menschen, die den Code **nicht** kennen.

---

## 10.6 Übergabe & Abnahme

Die **Abnahme** ist der formale Moment, in dem der Auftraggeber bestätigt, dass die Anforderungen erfüllt sind.

**Checkliste zur Übergabe:**

- [ ] Alle **Muss-Anforderungen** umgesetzt und getestet
- [ ] **Akzeptanzkriterien** nachweislich erfüllt (oder offene Punkte dokumentiert)
- [ ] Tests laufen (Unit/Integration/E2E), Ergebnis dokumentiert
- [ ] Betriebs- **und** Nutzerdokumentation vorhanden
- [ ] Bekannte Einschränkungen / offene Punkte transparent
- [ ] Quellcode übergeben (Repo, Zugänge), sauber committet

```mermaid
flowchart LR
    A[Testen] --> B[Doku erstellen]
    B --> C[Abnahme mit Auftraggeber]
    C --> D{Kriterien erfüllt?}
    D -- ja --> E([Übergabe])
    D -- nein --> A
```

!!! note "Bezug zur Abschlussprüfung"
    Genau dieser Ablauf – **Anforderungen → Konzept → Umsetzung → Test → Doku → Übergabe** – spiegelt ein typisches IT-Projekt und die Struktur deiner **Projektarbeit/Abschlussprüfung** wider.

---

## Kurzübungen

{{ task(file="tasks/tag10_01.yaml") }}

{{ task(file="tasks/tag10_02.yaml") }}

{{ task(file="tasks/tag10_03.yaml") }}

---

## Workshop

{{ task(file="tasks/workshop_k10.yaml") }}
