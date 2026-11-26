# Pilz-Sortiertisch V2.6 – Testversion

Interaktive Lernanwendung für die Sortierung von 40 Pilzbildern (acht Pilzarten), die Zuordnung von Merkmalsbeschreibungen und Artnamen sowie die Vorbereitung der Trainingsdaten für Machine Learning for Kids (ML4Kids).

## Dateien
- `index.html` – vollständige Anwendung (HTML, CSS und JavaScript in einer Datei)
- `1.jpg` bis `40.jpg` – alle verwendeten Pilzbilder
- `README.md` – diese Datei

## Auf GitHub Pages veröffentlichen
1. Ein neues **öffentliches Repository** anlegen, z. B. `sortiertisch_v2.6`.
2. `index.html`, `README.md` und alle 40 JPG-Dateien **direkt ins Hauptverzeichnis** des Repositories hochladen (keinen zusätzlichen Unterordner).
3. Unter **Settings → Pages → Build and deployment** `Deploy from a branch` einstellen, Branch `main`, Ordner `/(root)` und speichern.
4. Die angezeigte Website öffnen. Die URL ergibt sich aus dem GitHub-Namen und dem Repository-Namen.

## Version V2.6 – Änderungen gegenüber V2.5
- Neue kurze Willkommensseite (vor Phase 1).
- Einführungen aller drei Sortier- und Zuordnungsphasen mit nummerierten, untereinanderstehenden Handlungsschritten.
- In der Willkommensseite: „Schau dir die Pilze genau an.“
- Kompakte Trainingsansicht: je Gruppe **nur Artname und fünf Fotos**, damit das Übertragen bei geteiltem Bildschirm übersichtlicher ist.
- Freiwillige, zunächst geschlossene Hilfe **„Merkmale nachlesen“** mit den acht Kurzbeschreibungen in einem gemeinsamen Bereich.
- Die übrige Bedienlogik (Ziehen, Tippen, Überspringen, Rückgängig, Kontrolle, Feedback, automatische Speicherung) bleibt erhalten.

## Wichtige Testpunkte
- Startseite und die aufeinanderfolgenden Einführungsschritte prüfen.
- Phase 1, 2 und 3 einschließlich falscher Zuordnungen durchspielen.
- Browser neu laden und prüfen, ob der Stand wiederhergestellt wird.
- Die Trainingsansicht im Splitscreen mit ML4Kids testen; insbesondere das Ziehen der fünf Bilder und die Lesbarkeit der Gruppennamen.
- Auf einem Tablet die Touch-Bedienung sowie das Scrollen prüfen.

## Speicherung und Zurücksetzen
Fortschritt wird automatisch **nur lokal im jeweiligen Browser** gespeichert (`localStorage`). „Neu beginnen“ löscht den Fortschritt erst nach Bestätigung. Browserdaten löschen oder ein anderes Gerät nutzen kann den Stand verlieren. Die Anwendung bestätigt **nicht automatisch**, dass Bilder in ML4Kids angekommen sind; dies müssen die Lernenden dort überprüfen.
