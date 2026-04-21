# Sprint 3

**Sprintziel:** Implementierung einer grafischen Benutzeroberfläche (GUI) für die Hotline-Wissensdatenbank.

## Bearbeitete User Stories

- US6 – Grafische Benutzeroberfläche (GUI)

---

## Tasks

### US6 – Grafische Benutzeroberfläche (GUI)

**Tasks:**

- Auswahl und Einrichtung des GUI-Frameworks (tkinter)
- Implementierung des SunfishDesk Dark-Blue Themes
- Einbindung des SunfishDesk-Logos
- Darstellung aller Einträge in einer Tabelle (Treeview)
- Echtzeit-Suche über Suchfeld
- Eingabefelder für Frage und Lösung
- Buttons: Hinzufügen, Bearbeiten, Löschen, Leeren
- Automatische Fensterzentrierung beim Start
- Anbindung an bestehende Datenbankschicht (`database.py`)

**Bearbeitung:**

Paul Lang

---

## Probleme während des Sprints

- **tkinter-Kompatibilität auf macOS:** Das System-Python (3.9) enthält ein veraltetes Tk 8.5, das auf macOS 26 abstürzt.  
  Lösung: Migration auf Python 3.14 mit Tk 8.6.

- **Logo-Verzerrung:** Das Logo wurde anfangs mit falschem Seitenverhältnis skaliert.  
  Lösung: Dynamische Berechnung der Breite aus der Originalgröße (6912×3456).

- **Button-Farben auf macOS:** `tk.Button` ignoriert `bg`-Parameter auf macOS.  
  Lösung: Wechsel auf `ttk.Button` mit benutzerdefiniertem Style.

---

## Neue Funktionen

| Funktion / Klasse | Eingabe | Rückgabe | Beschreibung |
|---|---|---|---|
| `HotlineApp.__init__()` | – | – | Startet die GUI-Anwendung |
| `refresh()` | Suchbegriff (optional) | – | Lädt und filtert Tabelleneinträge |
| `hinzufuegen()` | Frage, Lösung | – | Fügt neuen Eintrag hinzu |
| `bearbeiten()` | ID, Frage, Lösung | – | Bearbeitet bestehenden Eintrag |
| `loeschen()` | ID | – | Löscht Eintrag nach Bestätigung |
| `leeren()` | – | – | Leert Eingabefelder und Auswahl |

---

## Ergebnis

Am Ende des Sprints verfügt das System über eine vollständige grafische Oberfläche:

- SunfishDesk Dark-Blue Design mit Logo
- Tabellenansicht aller gespeicherten Fragen und Lösungen
- Echtzeit-Suche
- Vollständige CRUD-Funktionen über die GUI
- Automatische Fensterzentrierung
