# Algorithmen und Struktogramme

In diesem Projekt werden mehrere Algorithmen verwendet, um die Funktionen der Hotline-Wissensdatenbank umzusetzen.

Die Darstellung der Abläufe erfolgt in vereinfachter Form nach den Regeln der Operatorenliste für Struktogramme.

Verwendete Grundoperationen:

- Einlesen von Eingaben
- Ausgaben in der Konsole
- Verzweigungen (Wenn-Bedingungen)
- Schleifen
- Funktionsaufrufe

Diese Operatoren sind Bestandteil der offiziellen Operatorenliste für Struktogramme. :contentReference[oaicite:1]{index=1}

---

# Algorithmus 1: Neue Frage speichern

Ziel:
Ein Hotline-Mitarbeiter kann eine neue Frage mit einer Lösung speichern.

Ablauf:

1. Benutzer gibt eine Frage ein
2. Benutzer gibt eine Lösung ein
3. Daten werden aus der Datenbank geladen
4. Neue ID wird berechnet
5. Eintrag wird zur Liste hinzugefügt
6. Daten werden gespeichert
7. Bestätigung wird ausgegeben

---

Pseudocode

```
Einlesen frage
Einlesen loesung

daten = lade_daten()

id = naechste_id(daten)

eintrag = {id, frage, loesung}

daten anhängen eintrag

speichere_daten(daten)

Ausgabe "Eintrag gespeichert"
````

---

# Algorithmus 2: Frage suchen

Ziel:
Hotline-Mitarbeiter können Fragen anhand eines Suchbegriffs finden.

Ablauf:

1. Benutzer gibt einen Suchbegriff ein
2. Datenbank wird geladen
3. Alle Einträge werden durchlaufen
4. Wenn Frage oder Lösung den Suchbegriff enthält → Treffer anzeigen

---

Pseudocode

```
Einlesen suchbegriff

daten = lade_daten()

Wiederhole für jeden eintrag in daten

Wenn suchbegriff in frage oder loesung

Ausgabe frage
Ausgabe loesung

Ende

````


---

# Algorithmus 3: Frage bearbeiten

Ziel:
Ein gespeicherter Eintrag kann verändert werden.

Ablauf:

1. Alle Fragen anzeigen
2. Benutzer gibt die ID ein
3. Eintrag wird gesucht
4. Neue Frage und Lösung werden eingelesen
5. Daten werden aktualisiert
6. Datenbank wird gespeichert

---

Pseudocode

````
daten = lade_daten()

Ausgabe alle fragen

Einlesen id

Wiederhole für jeden eintrag

Wenn eintrag.id == id

Einlesen neue_frage

Einlesen neue_loesung

Zuweisung frage = neue_frage

Zuweisung loesung = neue_loesung

speichere_daten(daten)

````
---

# Algorithmus 4: Frage löschen

Ziel:
Nicht mehr relevante Fragen können gelöscht werden.

---

Pseudocode

````
daten = lade_daten()

Ausgabe alle fragen

Einlesen id

Wiederhole für jeden eintrag

Wenn eintrag.id == id

eintrag entfernen

speichere_daten(daten)

````
---

# Hauptalgorithmus: Menüsteuerung

Das Programm wird über ein Menü gesteuert.

Der Benutzer wählt eine Funktion aus.

---

Pseudocode

````
Wiederhole solange Programm aktiv

Ausgabe Menü

Einlesen Auswahl

Wenn Auswahl == 1
    frage_hinzufuegen()

Wenn Auswahl == 2
    frage_suchen()

Wenn Auswahl == 3
    frage_bearbeiten()

Wenn Auswahl == 4
    frage_loeschen()

Wenn Auswahl == 5
    alle_fragen_anzeigen()

Wenn Auswahl == 0
    Programm beenden
````
---

# Modell des Systems

Das Programm folgt einer einfachen Architektur:

Benutzer  
↓  
Menüsteuerung (main.py)  
↓  
Service-Funktionen (hotline_service.py)  
↓  
Datenbankzugriff (database.py)  
↓  
JSON-Datei (datenbank.json)

---

# Zusammenfassung

Das System nutzt grundlegende Programmierstrukturen:

- Eingaben
- Ausgaben
- Bedingungen
- Schleifen
- Funktionsaufrufe

Damit wird eine einfache Wissensdatenbank für Hotline-Mitarbeiter umgesetzt.

# Struktogramm
<img alt="mermaid-diagram" src="https://github.com/user-attachments/assets/d06c2315-ecf9-44b2-9bb1-5366a55f7a4e" />

# Struktogram - wie im Unterricht besprochen

[struktogramm-12-3-2026.pdf](https://github.com/user-attachments/files/25928626/struktogramm-12-3-2026.pdf)




