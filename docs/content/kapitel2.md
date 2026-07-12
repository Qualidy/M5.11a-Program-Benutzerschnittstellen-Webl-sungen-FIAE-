# Kapitel 2 – Schnittstellenarten & Abgrenzung

<div class="kurs-progress">
  <div class="step done"></div>
  <div class="step active"></div>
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

- Was eine **Schnittstelle** ist und warum Software fast nur aus Schnittstellen besteht
- Die vier wichtigen Schnittstellenarten: **Mensch-Maschine**, **Software**, **Daten**, **Hardware**
- Wie du **Zuständigkeiten** und **Abgrenzungen** zwischen Systemteilen klar definierst
- Wie ein **Systemkontext-Diagramm** hilft, „Wer redet mit wem?" sichtbar zu machen
</div>

---

## So gehst du vor

1. Lies die Kapitelinhalte und ordne für ein Beispielsystem die Schnittstellen ein.
2. Bearbeite die **Kurzübungen** der Reihe nach.
3. Arbeite die **Workshop-Aufgabe** durch – dort grenzt ihr die Schnittstellen eures Projekts sauber ab.

---

## 2.1 Was ist eine Schnittstelle?

Eine **Schnittstelle** (engl. *interface*) ist eine definierte Übergabestelle, an der zwei Teile aufeinandertreffen und Informationen austauschen. Wichtig ist der **Vertrag** (Contract): Was wird übergeben, in welchem Format, wer ist verantwortlich? Solange sich beide Seiten an den Vertrag halten, können sie unabhängig voneinander entwickelt und ausgetauscht werden.

!!! info "Warum Schnittstellen zentral sind"
    Gute Schnittstellen ermöglichen **Entkopplung**: Du kannst z. B. das Frontend neu bauen, ohne die Datenbank anzufassen – solange die API-Schnittstelle gleich bleibt. Mehr dazu in Kapitel 9.

---

## 2.2 Mensch-Maschine-Schnittstelle (MMI / HMI)

Die **Mensch-Maschine-Schnittstelle** ist alles, worüber ein Mensch mit dem System interagiert – bei Weblösungen die **grafische Benutzeroberfläche (GUI)** im Browser.

- **Eingabe:** Klicks, Tastatur, Touch, Sprache
- **Ausgabe:** Bildschirm, Töne, haptisches Feedback
- **Ziel:** effizient, verständlich, barrierefrei (siehe Kapitel 3 & 4)

Dies ist die Schnittstelle, um die es in diesem Modul hauptsächlich geht – aber sie steht nie allein.

---

## 2.3 Software-Schnittstelle (API)

Eine **Software-Schnittstelle** verbindet Programme oder Programmteile miteinander. Der wichtigste Vertreter im Web ist die **API** (Application Programming Interface), oft als **REST-API** über HTTP.

```mermaid
flowchart LR
    A([Frontend / Browser]) -->|HTTP-Request GET /termine| B([Backend / API])
    B -->|JSON-Response| A
```

Das Frontend „weiß" nicht, wie das Backend intern arbeitet – es kennt nur den **Vertrag** der API (Endpunkte, Parameter, Antwortformat). Details folgen in Kapitel 8.

---

## 2.4 Datenschnittstelle

Eine **Datenschnittstelle** regelt den Austausch von **Daten** zwischen Systemen oder Komponenten – über Datenformate und Speicher.

| Beispiel | Format / Technik |
|---|---|
| Datenaustausch Web ↔ Server | JSON, XML |
| Import/Export | CSV, XLSX |
| Datenbankzugriff | SQL (z. B. MySQL, PostgreSQL) |
| Konfiguration | YAML, JSON, `.env` |

Entscheidend ist ein **klar definiertes Format**: Welche Felder, welche Datentypen, welche Pflichtangaben? Ein CSV-Export ist nur nützlich, wenn beide Seiten dieselbe Struktur erwarten.

---

## 2.5 Hardware-Schnittstelle

Eine **Hardware-Schnittstelle** verbindet Software mit physischen Geräten. Im Web meist über Geräte-APIs des Browsers abstrahiert.

| Hardware | Zugriff im Web (Beispiel) |
|---|---|
| Kamera / Mikrofon | `getUserMedia()` |
| Standort (GPS) | Geolocation API |
| Drucker | Druckdialog / `window.print()` |
| USB / Bluetooth-Gerät | WebUSB / Web Bluetooth (eingeschränkt) |

!!! warning "Sicherheit & Berechtigungen"
    Der Zugriff auf Hardware erfordert i. d. R. eine **ausdrückliche Nutzererlaubnis** und funktioniert meist nur über HTTPS. Plane das früh ein.

---

## 2.6 Zuständigkeiten & Abgrenzung

Wenn viele Teile zusammenspielen, muss klar sein: **Wer ist wofür verantwortlich?** Sonst entstehen doppelte Logik, Sicherheitslücken oder „das dachte ich, macht ihr".

**Typische Abgrenzung in einer Weblösung:**

| Verantwortung | Frontend (Client) | Backend (Server) |
|---|---|---|
| Darstellung / Layout | ✅ | – |
| Sofort-Feedback / UX-Validierung | ✅ | – |
| Verbindliche Validierung | (unterstützend) | ✅ |
| Geschäftslogik | – | ✅ |
| Datenbankzugriff | – | ✅ |
| Rechte & Authentifizierung prüfen | (Anzeige) | ✅ |

!!! danger "Merksatz zur Sicherheit"
    **Client-Prüfungen sind nur Komfort – die verbindliche Prüfung passiert immer im Backend.** Ein Angreifer kann das Frontend umgehen. (Mehr dazu in Kapitel 7 & 8.)

**Systemkontext-Diagramm** – zeigt das System und seine Schnittstellen nach außen:

```mermaid
flowchart TD
    U([Patient]) -->|GUI| S[Terminbuchungs-System]
    M([Praxisteam]) -->|GUI| S
    S -->|API| K[(Kalender/DB)]
    S -->|Daten| E([E-Mail-Dienst])
```

So ein Diagramm macht auf einen Blick klar, welche Schnittstellen es gibt und wer jeweils verantwortlich ist.

---

## Kurzübungen

{{ task(file="tasks/tag2_01.yaml") }}

{{ task(file="tasks/tag2_02.yaml") }}

{{ task(file="tasks/tag2_03.yaml") }}

---

## Workshop

{{ task(file="tasks/workshop_k2.yaml") }}
