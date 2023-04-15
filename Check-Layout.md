# Punkte zum Prüfen beim Layout von Artikel in Informationspraxis

## Titel

- Untertitel mit ":" vom Titel trennen (in der YAML-Datei packt man dann am Einfachsten den Titel sowie englischsprachigen Titel in Anführungszeichen, z.B. `"Titel: Untertitel"`)

## Abstract

- Abstracts mit mehreren Absätzen müssen in der YAML-Datei mit einem `|`eingeleitet werden, z.B.
```yml
abstract: |
    Erster Absatz.

    Zweiter Absatz.
```

## Text

- Anführungszeichen vereinheitlichen: im Markdown muss man einfach immer konsequent die doppelten Anführungszeichen `"` verwenden und dies wird dann im PDF automatisch in die deutschen Variante “...” verwandelt (ebenso bei einfachen Anführungszeichen). Eine Suche nach `„`, `“`, `”`  und Ersetzung dieser Varianten durch `"` sollte man immer mal standardmäßig machen.

## Überschriften

- Am Einfachsten kann man die korrekte Überschriftentiefe über das erzeugte Inhaltsverzeichnis kontrollieren. Beispielsweise deuten 0 in der Nummerierung darauf hin, dass eine Stufe fälschlicherweise übersprungen wurde.

## Bilder

- Werden Bilder an eine passende Stelle geschoben? Ggf. Bild im Text verschieben oder auch etwas kleiner machen mit `![](./media1.png){ width=50% }`
- Sind Bildunterschriften konsequent genutzt worden und im Fließtext mit Verweisen dazu gearbeitet worden?
- Bildunterschriften sollten immer mit "Abbildung" beginnen und durchnummeriert werden. Zudem kann man diesen Teil in Kapitälchen setzen mit `smallcaps`, z.B. `![[Abbildung 1:]{.smallcaps #Abb1} Beschreibung des Bildes](Abb1.svg)`.
- Das Bild kann mit einem Label versehen werden wie beim letzten Beispiel mit `#Abb1` und daraus kann man bei Verweisen dann einen internen Link `[...](#Abb1)` machen.
- Zusätzlich zu den Bildunterschriften mit einem weiteren Text beschrieben werden, welcher dann im HTML als Tooltip beim darüberfahren angezeigt wird. Solch ein Text kann im Markdown als zweites Argument nach dem Bildpfad eingegeben werden, z.B. `![...](Abb1.jpg "image title")`

## Zitationen und Literaturverzeichnis

- Zitationen im Text als Autor(nachname)-Jahr; ab 3 Autoren nur den ersten angeben mit "u. a." (die genaue Form ist vorgeschrieben, aber sollte konsistent sein)
- Einträge im Literaturverzeichnis
   - Autoren immer Nachname, Vorname; mehrere Autoren ebenfalls mit Komma trennen; zwei Autoren mit & verbinden
   - Name des Journals / übergeordneten Werkes kursiv gesetzt
   - DOI als https-URL schreiben bzw. URL hinzufügen
   - Keine Abkürzungen verwenden
- Keine Kapitälchen oder durchgehende Großschreibung für egal was
- Weitere Details: https://journals.ub.uni-heidelberg.de/index.php/ip/about/submissions#Zitierstil
- interne Anker in MD als `[]{#Name .anchor}` im Literaturverzeichnis setzen und über `[...](#Name)` in der Zitation darauf verweisen

tbc