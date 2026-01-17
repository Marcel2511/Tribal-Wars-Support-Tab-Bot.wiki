# Tabtool– Nutzung & Dokumentation

## Übersicht

Dieses Tool dient zur automatisierten Berechnung und Planung von Tabs auf Basis einer SOS-Anfrage, eigener Truppen, Unterstützungen sowie definierter Zeitfenster.

---

## Nutzung & Eingaben

### Welt
- Ausschließlich die **Welt-Nummer** angeben (z. B. `236`, `237`, `238`)
- **Kein** Präfix wie `DE`, `EN` oder Ähnliches verwenden

---

### LZ-Multiplikator
- Angabe **in Prozent**
- Beispiel:  
  `10` entspricht **10 % Laufzeitverkürzung** (Stammeslevel 10)

---

### SOS-Anfrage
- Die **SOS-Anfrage direkt aus Die Stämme kopieren**
- Unverändert in das Feld **SOS-Anfrage** einfügen

---

### Eigene Truppen
1. In *Die Stämme*:
   - **Öffnen → Übersichten → Truppen**
2. Gesamte Tabelle markieren (`Strg + A`)
3. Kopieren (`Strg + C`)
4. In das Feld **Eigene Truppen** einfügen

**Hinweis:**  
Falls **nicht alle Truppen** berücksichtigt werden sollen, vorab eine **entsprechende Gruppe** erstellen.

---

### Unterstützungen (optional)
1. In *Die Stämme*:
   - **Übersichten → Eintreffend → Unterstützungen**
2. Gesamte Tabelle markieren (`Strg + A`)
3. Kopieren (`Strg + C`)
4. In das Feld **Unterstützungen** einfügen

- Dieses Feld ist **optional**
- Die Tabberechnung funktioniert auch ohne eingetragene Unterstützungen

---

### Support-Filter
- Standardwert: `0`
- Filtert Angriffe aus der SOS-Anfrage heraus, **für die bereits ein Tab läuft**

**Bedeutung der Werte:**
- `0` → nur exakte Übereinstimmung der Ankunftszeit
- `1` → 1 Sekunde Toleranz nach hinten
- höhere Werte → entsprechend größerer Zeitpuffer

---

## Einheiten-Auswahl

- Die gewünschte **Tabgröße** wird über Checkboxen und Eingabefelder definiert
- **Schwerter und Katapulte** müssen nicht explizit ausgewählt werden  
  → Laufzeitmanipulation erfolgt automatisch, sofern möglich
- Standardmäßig werden **immer 5 Spione** mitgeschickt, sofern vorhanden

**Wichtig:**  
Nach der Auswahl unbedingt **„Kombination hinzufügen“** anklicken,  
ansonsten erfolgt **keine Berechnung**.

---

## Zeitfenster

- Beliebig viele Zeitfenster können hinzugefügt werden
- Kein Zeitfenster definiert → **keine zeitliche Begrenzung**

---

## Tabs berechnen

- Start über den Button **„Berechne Tabs“**
- Voraussetzungen:
  - Feld **SOS-Anfrage** korrekt ausgefüllt
  - Feld **Eigene Truppen** korrekt ausgefüllt

### Erfolgsfall

Nach erfolgreicher Berechnung erscheint ein Ergebnisfenster:

![Ergebnisfenster](https://github.com/user-attachments/assets/979431a4-e4c2-4cc1-adcb-332fadc7f2ba)

---

## Reporting & Weiterverarbeitung

- Das Reporting ist selbsterklärend aufgebaut
- Über **„Unmatched als SOS kopieren“**:
  - Alle Angriffe, für die **keine Tabs** gefunden wurden, werden erneut als SOS-Anfrage ausgegeben
  - Diese können direkt wiederverwendet werden

---

## Export & Import

Sobald **mindestens ein Tab** gefunden wurde, stehen folgende Optionen zur Verfügung:

### Exportmöglichkeiten
- Export als **Textdatei**
- Direkter **Import in DS Ultimate**, sofern ein API-Key vorhanden ist

---

### DS Ultimate API-Key
- Eingabe und Speicherung über den Menüpunkt **„Menü“**
- Bei Fragen: Discord **marcel6301**

---

### Hinweis zum Laufzeit-Multiplikator
Wenn:
- ein Laufzeit-Multiplikator aktiv ist **und**
- der Export über **Textdatei** erfolgt

muss nach dem Import in DS Ultimate der **Stammes-Skill** über die **Massenbearbeitung** gesetzt werden.

---

## Beispiel – Oberfläche

![Hauptoberfläche](https://github.com/user-attachments/assets/c43d225d-d694-421b-8f1a-f8e9c301244d)
