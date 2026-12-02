# Raumakustik — Recherche, Modelle und Lehrgrafiken

Recherchiert und geprüft am **2. Dezember 2026**. Die Einheit ergänzt das Studiotechnik-Hörlabor vor dem Modul Mikrofonierung. Fokus ist die Entscheidung für eine konkrete Aufnahme; Hinweise für Abhörräume werden nicht pauschal auf Aufnahmeplätze übertragen.

## Fachquellen und Verwendung

| Primärquelle | Beitrag zur Einheit |
|---|---|
| [Neumann: Acoustic requirements for recording and mixing](https://www.neumann.com/en-gb/knowledge-base/neumann-im-homestudio/homestudio-academy/what-are-the-acoustic-requirements-for-recording-and-mixing) | Unterschiedliche Klangziele für Aufnahme und Abhöre |
| [Neumann: Recording basics, part 5](https://www.neumann.com/en-us/knowledge-base/neumann-im-homestudio/homestudio-academy/recording-basics-part-5/) | Aufnahmezonen, Flatterecho, Video mit praktischen Beispielen |
| [Neumann: Improve room acoustics](https://www.neumann.com/en-in/knowledge-base/neumann-im-homestudio/homestudio-academy/how-to-improve-the-room-acoustics-in-your-home-studio) | Absorbertiefe, Wandabstand, unterschiedliche Bassabsorber |
| [DPA / Eddy Bøgh Brixen: 10 important facts about acoustics for microphone users](https://www.dpamicrophones.com/mic-university/background-knowledge/10-important-facts-about-acoustics-for-microphone-users/) | Geräuschquellen, Aufnahmekontext, externe Hörbeispiele |
| [GIK / Glenn Kuras: Basics of Room Setup](https://www.gikacoustics.net/blogs/knowledge-base/basics-room-setup-acoustic-panels-bass-traps) | Flatterecho an beteiligten Raumflächen prüfen |
| [Shure: How to Record and Mix Vocals](https://www.shure.com/en-US/insights/how-to-record-and-mix-vocals) | Absorption hinter der singenden Person |
| [RealTraps / Ethan Winer: Testing Air Gaps](https://realtraps.com/art_gaps.htm) | Dokumentierter Vergleich verschiedener Montageabstände |
| [Genelec: Improving room acoustics](https://www.genelec.com/en/improving-room-acoustics) | Grenzen dünner Absorber, Absorption und Diffusion |
| [Auralex: Sound isolation overview](https://auralex.com/sound-isolation-overview/) | Schallübertragung von Innenraumakustik unterscheiden |
| [ETH Zürich / Christian Frick: Basics in room acoustics (PDF)](https://aa.arch.ethz.ch/wp-content/uploads/2023/10/AA_room_acoustics_basics.pdf) | Reflexionsgeometrie und frequenzabhängige Streuung |
| [amcoustics / Andreas Melcher: Room modes theory](https://amcoustics.com/articles/roommodes/) | Ortsabhängige Resonanzmuster und axiale Moden |
| [amroc](https://amcoustics.com/tools/amroc) | Weiterführende räumliche Modendarstellung |
| [REW: Getting started](https://www.roomeqwizard.com/help/help_en-GB/html/gettingstarted.html) | Messprinzip, Messmikrofon, Quelle und Empfangsposition |
| [REW: Getting set up for measuring](https://www.roomeqwizard.com/help/help_en-GB/html/calsoundcard.html) | Signalweg, Kalibrierung, Verarbeitung ausschalten |
| [REW: Check levels](https://www.roomeqwizard.com/help/help_en-GB/html/measurementlevel.html) | Pegelprüfung und Übersteuerung vermeiden |
| [REW: Impulse graph](https://www.roomeqwizard.com/help/help_en-GB/html/graph_impulse.html) | Impulsantwort, ETC, zeitliche Reflexionssuche |
| [REW: Waterfall graph](https://www.roomeqwizard.com/help/help_en-GB/html/graph_waterfall.html) | Frequenzabhängiges Abklingen, vergleichbare Darstellung |
| [REW: RT60 graph](https://www.roomeqwizard.com/help/help_en-GB/html/graph_rt60.html) | T20/T30 und Grenzen pauschaler RT60-Werte im kleinen Raum |
| [REW: Room simulator](https://www.roomeqwizard.com/help/help_en-GB/html/modalsim.html) | Grenzen geometrischer Modelle |
| [Kardous & Shaw / NIOSH: Evaluation of smartphone sound measurement applications using external microphones](https://stacks.cdc.gov/view/cdc/203482) | Geräte- und Kalibrierabhängigkeit von Smartphone-Pegelmessungen |
| [mdw / Mischa Janisch: Aufnahmesaal und Regieräume](https://www.mdw.ac.at/magazin/2020/11/24/aufnahmesaal-und-regieraeume/) | Deutschsprachiges Beispiel professioneller Aufnahme- und Regieräume |

Die fremden Texte wurden nicht übernommen oder vollständig übersetzt. Die deutschen Unterrichtstexte sind knappe, eigenständige Zusammenfassungen. Der Raumcheck, die Entscheidungshilfe und das Protokoll verbinden diese Erkenntnisse zu eigenen Lernaufgaben. Minutenangaben und Versuchsabläufe sind didaktische Vorschläge, keine Messnorm.

## Bewusst nicht pauschal übernommene Aussagen

- Kein universeller RT60-Sollwert für jedes Instrument und jede Raumgröße.
- Keine feste Prozentposition als „richtiger“ Aufnahmeplatz.
- Keine garantierte untere Wirkfrequenz allein aus Materialdicke oder Luftspalt.
- Keine Gleichsetzung poröser Absorption mit Schalldämmung.
- Keine Gleichsetzung eines Bücherregals mit einem berechenbaren Breitbanddiffusor.
- Keine Behauptung, unregelmäßige Wände würden alle Moden beseitigen.
- Kein Schluss von einer kurzen Klatschantwort auf kontrollierten Bass.
- Keine Übertragung der NIOSH-Ergebnisse zu ausgewählten Pegelmesssystemen auf beliebige heutige Raumakustik-Apps.

Herstellerquellen enthalten unterschiedliche Näherungen und teilweise Verkaufsargumente. Die Einheit nutzt ihre technischen Hinweise zusammen mit offizieller Messdokumentation und institutionellen Lehrquellen. Sie ist keine bautechnische Ausführungsplanung und enthält keine Produktempfehlungen.

## Interaktives Modenmodell

Eigene Implementierung ohne externe Bibliothek oder Messzugriff. Angezeigt werden die ersten drei axialen Ordnungen je Dimension eines ideal rechteckigen Raums mit starren Grenzen:

`f_n = n × 343 / (2 × D)`

Die räumliche Kurve zeigt nur die relative Druckamplitude einer ausgewählten Mode:

`|cos(n × π × x / D)|`

Dabei sind `D` und `x` in Metern, `n` ist die Ordnung, die angenommene Schallgeschwindigkeit beträgt 343 m/s. Das ist keine Gesamtpegel- oder Abklingprognose. Anregung durch die Quelle, reale Wandimpedanz, Öffnungen, Absorption sowie tangentiale und schräge Moden fehlen bewusst. Die Anzeige dient zum Formulieren einer Prüfhypothese. Ein Druckminimum einer Mode bedeutet nicht allgemeine Stille.

Kontrollbeispiel: 5 × 4 × 2,5 m → Grundfrequenzen 34,3 Hz, 42,875 Hz und 68,6 Hz. Die zweite Längsmode liegt ebenfalls bei 68,6 Hz.

## Acht eigene Abbildungen

Alle SVGs in `assets/room/` sind neue, schematische Lehrgrafiken im Stil des bestehenden Mikrofonierungsmoduls. Keine Herstellerillustration wurde kopiert oder nachgezeichnet. Sie sind nicht maßstabsgetreu. Titel und Textalternativen stehen in den SVG-Dateien sowie in `manifest.json`.

| Datei | Lernzweck |
|---|---|
| `room-survey.svg` | Geräuschquellen und Aufnahmezonen prüfen |
| `noise-vs-acoustics.svg` | Schallübertragung versus Reflexionen innerhalb des Raums |
| `flutter.svg` | Wiederholte Reflexionswege und gezielter Test |
| `early-reflections.svg` | Direkter und gespiegelter Schallweg |
| `axial-mode.svg` | Druckamplitude der ersten axialen Mode |
| `absorber-depth.svg` | Materialtiefe, Luftspalt und Montage |
| `recording-zone.svg` | Offene Aufnahmezone mit mobilen Absorbern |
| `compare-takes.svg` | Kontrollierter Vorher/Nachher-Vergleich |

Externe Audio- und Videobeispiele werden auf ihren Originalseiten geöffnet, nicht ins Repository kopiert. Alle neuen Grafiken, der Entscheidungshelfer, das Modenmodell und das Raumprotokoll funktionieren lokal ohne Netzwerkzugriff. Notizen werden nur im lokalen Browser gespeichert und können als Text exportiert werden.
