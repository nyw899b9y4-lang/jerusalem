# Jerusalem – Oben und Unten · Projektübergabe

Stand: 6. November 2026. Kartografisch-künstlerische Arbeit: Esri-Satellitenbild als „Unten“, hebräische Kalligraphie des himmlischen Jerusalem (von Gabriel) als „Oben“, mit digitalen Buchstabenebenen aus Psalm 119.

## Orte

| Was | Wo |
|---|---|
| **Hauptquelle** (Online-Fassung mit Satellitenbild) | `index.html` in diesem Repository |
| Öffentliche Seite | https://nyw899b9y4-lang.github.io/jerusalem/ (GitHub Pages, `main`, Wurzel). Browser speichern bis 10 min zwischen → zum Prüfen `?v=N` anhängen |
| Repository | https://github.com/nyw899b9y4-lang/jerusalem (Claude-GitHub-App installiert, Schreibrecht nur für dieses Repo) |
| Lesefassung (Claude-Artefakt, ohne Satellit) | https://claude.ai/artifact/V1A2G6EYPC42Xq4YKWh9Ly |
| Prüffassung (Artefakt, mit Prüfzeichen zum Verschieben) | https://claude.ai/artifact/EQJp4Xv7VLf8fkjpGtJXjy |
| Tehillim-119-Lernseite (Clipgrenzen, Wortzeiten, Datenbank `clips_adler`) | https://claude.ai/artifact/5Ffibe7sZTuuK3M3gucHxK |
| Mem-Fenster Jes 9,6 / Neh 2,13 (Codex Leningradensis) | https://claude.ai/artifact/42kMrP37yuJ6zRLiii3LkX |
| Eigenständige Unterseite **Draufsichten** (8 synchrone Tafeln: Esri heute, Esri-Archiv Wayback ab 2014 mit Datumswahl, Fliegerbilder 1917/18 [Mosaik Dalman Tafel 9 (Ähnlichkeit, 2 Passpunkte) + 16 (affin, 4) + 13 (affin, 3) + 5 (Homographie, 7), Passpunkte im Esri-Bild abgelesen, `FLIEGER[i].pp`], Wilson-Plan 1864–65/1876 [Harvard-COG in EPSG:3857, kachelweise mit geotiff.js, YCbCr→RGB], EPFL 1840–1940, OSM, Sentinel-2, Gelände; Ziele Altstadt/Grabeskirche/Damaskustor/Tempelberg) | `draufsichten.html` → https://nyw899b9y4-lang.github.io/jerusalem/draufsichten.html (EPFL-Daten eingebettet; Ausnahme von „nur index.html“) |
| Eigenständige Unterseite **Flug 1918** (Stadtmauer aus OSM im Raum, Gelände AWS, Doppeldecker fliegt die Aufnahmestellen von Dalman Tafel 13 und 5 an und legt die Fotos ortsgetreu aufs Gelände; Aufbau in Stufen über einen Knopf: 1. nur Stadtmauer im leeren Raum (echte Höhen), 2. + Gelände und Tornamen, 3. + Flugzeug und erste Fotoposition, dann „Nächste Fotoposition“ – ohne Animation und ohne Flugzeug: Lichtpunkt an der Spitze der Sichtpyramide (Kamerastandort), Kegel und Foto stehen sofort an der Position (Flugcode bleibt im Hintergrund erhalten); Original schwarz-weiß im Gelände, rechts immer das KI-Lesebild; Standard: Höhe gestaucht, Flugweg so, dass das Flugzeug jede Fotoposition in Richtung der Bildoberkante überfliegt (Annahme: Oberkante = Flugrichtung; a.blick: Tafel 13 ≈ 352°, Tafel 5 ≈ 293°), Kamera hinter dem Flugzeug in Flugrichtung, Kompass N/O/S/W, KI-Lesebild ungedreht wie die Aufnahme; Dalman-Text in drei Stufen über ⓘ; Ansichten Mitfliegen und Über die Schulter (Flugzeug fast maßstäblich im Vordergrund), Blick des Fotografen; Flugzeug mit Lichthof, Lotlinie, Höhenschild und Mindestgröße; eigener Canvas-Zeichner, weil openbible.info kein CORS sendet) Keine sichtbare Schrift: alle Texte (Titel, Tornamen, Kamerahöhe, Aufnahmedaten, Dalman-Text in Stufen, Quellen) hinter kleinen ⓘ-Symbolen; Knopf nur ⏭, Kompass N/O/S/W bleibt. | `flug-1918.html` → https://nyw899b9y4-lang.github.io/jerusalem/flug-1918.html |
| Damaskustor-Perspektive | nicht mehr öffentlich (seit 9a91d34, privat beim Nutzer, Foto eingebettet); letzter öffentlicher Stand a2b95b9 |
| Audio: Alexander Adler, Mem-Verse 97–104 | `audio/adler_v97.mp3` … `adler_v104.mp3` (zusätzlich als data-URI in der Seite) |

## Arbeitsablauf (sparsam)

1. Repository holen: `git clone --depth 1 https://github.com/nyw899b9y4-lang/jerusalem`
2. **Nur `index.html` ändern.** Die übrigen Fassungen werden abgeleitet:
   `python3 werkzeug/baue.py` → `aus/Jerusalem-Oben-Unten-Lesefassung.html` (Download, offline) und `aus/oben-unten-lesefassung.html` (Artefakt). Das Skript prüft die JS-Syntax.
3. Testen mit Playwright/Chromium (`file://…/index.html`, Netz sperren: `page.route(/^https?:/, r => r.abort())`; Kacheln fehlen dann, alles andere läuft). iPhone: `devices['iPhone 13']`.
4. `git commit` + `git push` → Seite in ~1 min aktuell. Git-Verlauf ersetzt die früheren `_vorher`-Sicherungskopien.
5. Nur bei Bedarf: Artefakt Lesefassung mit `aus/oben-unten-lesefassung.html` neu veröffentlichen.
6. **Prüffassung und alte Vollfassung (`jerusalem-oben-unten.html`) sind eingefroren** (Stand 6.11.); nur für neue Korrekturrunden mit Prüfzeichen wieder aufnehmen.

Wünsche möglichst gesammelt schicken (mehrere Änderungen pro Runde) – das spart Durchläufe.

## Geometrie

- Kalligraphie 4538 × 6000 px; Bildmitte auf 31.7742992 N / 35.2336878 O, Drehung 3°, 1,143047 m pro Bildpixel. In 16 Kacheln (iOS).
- `bildZuGeo(x, y)` und `geoZuBild(lat, lon)` im Code.
- Goldener Kreis (Polar 782): Mitte X 2416,78 / Y 2595,40 (das Aleph, Schnitt der Achsen), r 1333,76 px, 782 Segmente.
- Lagecodes der Buchstaben: 0 Zeile unten, 1 Spalte links (90°), 2 Zeile oben (kopfüber), 3 Spalte rechts (270°).

## Ebenen (Abschnitte in index.html, Kommentar `// ---- …`)

| Ebene | Inhalt |
|---|---|
| Polar 782 | 30 Buchstaben von וישם לך שלום (Num 6,26) am Kreis; die 3 großen blauen sind offene מ (Mem-Fenster beim Berühren); Achsen schneiden im Aleph |
| Waw | Ps 119,41–48, 213 Buchstaben (`WAW_BST`), 8 Anfangs-Waw orange, Umlauflinien gelb in den Zeilenlücken |
| Resch | Ps 119,153–160, 215 Buchstaben (`RESCH_BST`), Initialen türkis |
| Chet | 8 große ח an den Strahlenden je Tor, hellgelb; unter Schwärze hebräische Tornamen (weiß, 32) |
| Mem | Ps 119,97–104, 213 Buchstaben (`MEM_BST`, `MEM_VERS`, `MEM_INITS`), innerste Spirale in zwei Windungen; Klick spielt Vers; Wortleuchten türkis (`MEM_WORT`, `MEM_WZEIT`) |
| Frequenz-Lupe | im leeren Strahlfeld NO des Quadrats, Umriss aus der Tinte (`LUPE_FELD`), Fluss innen→außen, 0–2500 Hz quer zur Mittellinie |

**Abweichungen der Kalligraphie** (weiß, Fenster mit ganzem Vers, Knopf „Gabriel check up“):
1. Waw V. 46 „ולא אבוש“ – 2. א fehlt („ולא נבוש“) – X 1833 / Y 2887
2. Mem V. 104 „ארח“ → „ארך“ – X 2066 / Y 2799
3. Mem V. 103 „אמרתך“ – ך fehlt – X 2637 / Y 2837

## Bedienung der Online-Fassung

- Start: nur Satellitenbild + „סֹבּוּ צִיּוֹן“; nur **Antippen** startet (Wischen nicht – sonst kein Ton).
- Intro: Kalligraphie 70 → 100 → aus · Schwärze (7,5 s) · חֵילוֹתֶיהָ 2 s · רוּחַ 2 s · Psalmtext, Kalligraphie 100 %. Ton: ganze Mem-Strophe ab dem Antippen.
- Menü: Kalligraphie + Regler · Buchstaben und Polar 782 · Schwärze · Ton · חֵילוֹתֶיהָ (Waw→ו, Resch→ר, Mem ab V. 98 → מַיִם) · רוּחַ (zusätzlich Waw/Resch/Chet hellblau) · Gabriel check up.
- Startzoom je Gerät: goldener Kreis füllt den Ausschnitt (MacBook 14″ ≈ 15,25, iPhone ≈ 13,75); eine halbe Stufe darunter nur Tor-Punkte (Name beim Überfahren).
- Zoomstufe beim Überfahren von +/−; Mauskoordinaten (GPS + Bild-X/Y) daneben.
- Mar Saba: vorerst ausgeblendet (Koordinaten im Code).

## Arbeitsstand außerhalb der Seite (nicht im Repo)

- Großes ם auf dem Tempelberg segmentiert (Fläche ≈ 5250 m², Innenraum ≈ 1570 m²) mit Ost-Vektor im oberen und West-Vektor im unteren Balken (geografisch, Breitengrad konstant) – noch nicht in die Seite integriert.
- Tafeln: Bauphasen der Westmauer; die 30 Schofar-Töne mit den Zeichen der Jewish Encyclopedia.

## Gewohnheiten

- Antworten auf Deutsch; Hebräisch mit Nikud, Aussprache kursiv; Übersetzungen eigene, nah am Wortlaut; Quellen nennen.
- Bevorzugter Browser am Mac: Edge; Gerät unterwegs: iPhone.

## Unterseite kinneret.html (Skizze, Dez. 2026)
- 3D-Raum zum See Genezareth (יָם כִּנֶּרֶת *Jam Kinéret*) nach dem Muster von flug-1918.html: Stufe 0 nur Uferlinie (OSM, −210 m), Stufe 1 Gelände (AWS z11, Wasser dunkelblau) + ⓘ-Ortsnamen, dann sechs Fotopositionen in der Reihenfolge Tafel 57, 54, 56, 55, 52, 53 (Dalman/openbible).
- Kamerastandorte, Höhen, Blickrichtungen und Bildwinkel sind **geschätzt** (`pose` je Aufnahme); Bodenecken per Strahl gegen das Gelände. Noch keine Fotos aufs Gelände gelegt. Tafel 52: Dalman nennt Südwest, der Bildinhalt spricht für Ost – so angesetzt.
- Fotopositionen im Schulterblick: hinter der Lichtspitze, Blick entlang der Bildachse, Bild-oben = Szene-oben. Posen 54/55/56 nach dem Bildinhalt gedreht (Angaben auf der Seite).
- Vier Fenster wie im 3D-Programm (dieselbe Seite als iframe mit ?ansicht=weite|oben|see, Abgleich über BroadcastChannel 'kinneret'): Weite von Jerusalem bis zum Libanon (AWS z8, Raster 2,5 km, Höhen ×3), Blick von Südsüdwest – Rücken nach Ägypten – über den See zu Hula, Hermon, Damaskus; Jordan mit Dan, Hermon (Banias), Snir (Hasbani) aus OSM in allen Fenstern, Draufsicht Norden oben, Totale über dem See (ohne Infokästen und Kompass, nur die aktuelle Kamera), Schulterblick (Hauptfenster mit ⏭, ohne Infokästen; Seitenbeschreibung in der rechten Spalte).
- Infokästen der Orte und der Kamera: ⓘ öffnet; Kopfleiste mit ⠿ verschieben, ⊕/⊖ weiter entfalten (Zusatz, Lage, Wikipedia-Suche bzw. Pose), ▁ minimieren, × schließen (setzt die Verschiebung zurück).
- ◎ Totale (im Hauptfenster ausgeblendet, jetzt eigenes Fenster): alle sechs Lichtpunkte mit Lot, Sichtpyramiden und gestricheltem Weg; Antippen eines Lichtpunkts springt in dessen Schulterblick.
