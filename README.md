# notebook-digitalization

Handschriftliche Notizbücher fotografieren, per Vision-Modell transkribieren
und als durchsuchbare Markdown-Notizen in einen Obsidian-Vault einspeisen —
ohne das Handschreiben aufzugeben.

Derselbe Weg trägt Marginalia aus gelesenen Büchern in den Zettelkasten und
verknüpft sie mit der jeweiligen Buchnotiz.

## Ansatz

Eine Markdown-Datei pro Notizbuchseite, mit Rohtranskript und eingebettetem
Foto. Keine automatische Zerlegung in einzelne Zettel: die Pipeline macht
Notizbücher auffindbar, sie trifft keine Entscheidungen über Inhalte.
Struktur entsteht von Hand.

Notizbücher und gelesene Bücher teilen dasselbe Datenmodell — ein Textstück,
gebunden an **Quelle + Seite**. Deshalb eine Pipeline statt zweier.

## Notizen zur Umsetzung

Ein paar Dinge, die beim Entwurf nicht offensichtlich waren:

- **Kein Fine-Tuning nötig.** Aktuelle Vision-Modelle lesen Handschrift gut
  genug. Ein eigenes Handschriftmodell zu trainieren kostet Tage manueller
  Transkription, um Cent-Beträge an API-Kosten zu sparen.
- **Google Photos scheidet als Quelle aus.** Die `photoslibrary.readonly`-Scopes
  wurden am 2025-03-31 abgeschaltet; eine App kann nur noch Medien lesen, die
  sie selbst hochgeladen hat.
- **Mehr als ~1500 px lange Kante bringt nichts.** Die API skaliert Bilder
  intern herunter. Bei kleiner Schrift ist der Hebel, die Seite zu halbieren
  und beide Hälften einzeln zu schicken.
- **Fotos gehören nicht in Git.** JPEGs werden nicht deltakomprimiert, jede
  nachbearbeitete Version bleibt zusätzlich in der Historie. Sie liegen im
  Vault (damit Obsidian-Einbettungen funktionieren) und werden per
  `.gitignore` ausgeschlossen; Sicherung über Datei-Replikation.

## Status

Frühe Phase. Als Nächstes: Transkriptionsqualität an einer Stichprobe messen,
bevor Infrastruktur gebaut wird.
