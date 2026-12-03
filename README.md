# React Food Order

Eine kleine Essensbestell-App: Mahlzeiten ansehen, in den Warenkorb legen und eine Bestellung absenden.

- **Frontend:** React 18 + Vite (Projektroot)
- **Backend:** Express-Server in `backend/`, liefert die Mahlzeiten und speichert Bestellungen

## Voraussetzungen

- [Node.js](https://nodejs.org/) inkl. npm

## Installation

Abhängigkeiten für Frontend und Backend installieren:

```bash
npm install
```

```bash
cd backend
npm install
```

## App starten

Frontend und Backend laufen getrennt, du brauchst also **zwei Terminals**.

### 1. Backend starten

```bash
cd backend
npm start
```

### 2. Frontend starten

In einem zweiten Terminal im Projektroot:

```bash
npm run dev
```

Die App öffnest du unter http://localhost:5173.

> **Wichtig:** Starte immer zuerst das Backend. Läuft es nicht, können die Mahlzeiten nicht geladen werden und die Seite bleibt leer.

Beenden kannst du beide Server mit `Ctrl + C` im jeweiligen Terminal.

## Weitere Befehle

| Befehl            | Beschreibung                                       |
| ----------------- | -------------------------------------------------- |
| `npm run dev`     | Startet den Entwicklungsserver                     |
| `npm run build`   | Erstellt einen Production-Build im Ordner `dist/`  |
| `npm run preview` | Zeigt den Production-Build lokal an                |
| `npm run lint`    | Prüft den Code mit ESLint                          |

## Projektstruktur

```
├── backend/        Express-Server (app.js), Daten in backend/data, Bilder in backend/public
├── public/         Statische Dateien für das Frontend (z. B. logo.jpg)
├── src/
│   ├── components/ React-Komponenten
│   ├── hooks/      Custom Hooks (useHttp)
│   ├── store/      Context für Warenkorb und Ablauf
│   └── util/       Hilfsfunktionen
├── index.html
└── vite.config.js
```
