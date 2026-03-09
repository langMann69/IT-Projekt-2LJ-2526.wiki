# Sprint 1

Sprintziel:
Grundfunktion der Hotline-Datenbank entwickeln.

---

# Bearbeitete User Stories

US1 – Frage speichern  
US2 – Fragen suchen

---

# Tasks

US1 – Frage speichern

Tasks:

- Funktion zum Eingeben von Frage und Lösung erstellen
- Speicherung der Daten in einer Datei implementieren
- JSON-Datenstruktur definieren

Bearbeitung:
- Paul Lang

---

US2 – Fragen suchen

Tasks:

- Suchfunktion implementieren
- Eingabe eines Suchbegriffs ermöglichen
- Treffer anzeigen

Bearbeitung:
- Dennis

---

# Probleme während des Sprints

- Entscheidung über das richtige Dateiformat
- Lösung: Nutzung einer JSON-Datei statt einer einfachen Textdatei

Grund:
JSON ist strukturierter und einfacher zu durchsuchen.

---

# Übersicht der Funktionen

| Funktion | Eingabe | Rückgabe | Beschreibung |
|--------|--------|--------|--------|
| lade_daten() | - | Liste | Lädt alle gespeicherten Fragen aus der Datenbank |
| speichere_daten(daten) | Liste | - | Speichert alle Fragen in der JSON-Datei |
| frage_hinzufuegen() | Frage + Lösung | - | Fügt eine neue Frage zur Datenbank hinzu |
| frage_suchen() | Suchbegriff | Trefferliste | Zeigt passende Fragen an |

---

# Modell des Systems

Das System besteht aus drei Hauptkomponenten:

1. Benutzeroberfläche (Konsole)
2. Programmlogik
3. Datenspeicherung

Struktur:

Benutzer → Menü → Service-Funktionen → Datenbank (JSON-Datei)

---

# Planung für nächsten Sprint

Für den nächsten Sprint wurde vereinbart:

- Funktion zum Bearbeiten von Fragen
- Funktion zum Löschen von Fragen
- Verbesserung der Benutzerführung