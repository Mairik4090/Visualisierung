# Wie hängen KI-Konzepte zusammen?

Für diese Studienarbeit habe ich 19 Begriffe aus der Geschichte der künstlichen Intelligenz in einer interaktiven Grafik verbunden. Die Zeitleiste zeigt, wann die Konzepte im Datensatz auftauchen. Im Graphen kannst du verfolgen, welche Ideen miteinander verknüpft sind.

Ein Beispiel sind große Sprachmodelle. Von dort führen im Graphen zwei Wege zurück, einer zur Transformer-Architektur und einer zur Sprachverarbeitung. Der Datensatz ist eine vereinfachte Auswahl für die Visualisierung.

## Lokal ausprobieren

```bash
cd ki-stammbaum
pnpm install
pnpm dev
```

Öffne anschließend [die Visualisierung](http://localhost:3000/stammbaum). Unter `/` siehst du die zugrunde liegenden Daten.

## Im Code

- [Nuxt-Seite](ki-stammbaum/pages/stammbaum.vue) verbindet die Auswahl in der Zeitleiste mit dem Graphen.
- [Zeitleiste](ki-stammbaum/components/Timeline.vue) gruppiert die Einträge je nach Zoomstufe mit D3.js.
- [Datensatz](ki-stammbaum/public/data/ki-stammbaum.json) enthält Beschreibungen, Jahreszahlen und Verbindungen.

Entwickelt mit Nuxt 3, Vue, TypeScript und D3.js.
