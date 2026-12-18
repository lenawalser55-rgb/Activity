# Wortwerk – Zeichnen, Pantomime und Erklären

Wortwerk ist ein digitales Lernspiel, mit dem Kinder Begriffe auf unterschiedliche Arten darstellen und erraten. Es fördert den Wortschatz, das Sprachverständnis, die Ausdrucksfähigkeit, die Kreativität sowie die Zusammenarbeit.

## Zielgruppe

Für alle Schulstufen, vom Kindergarten bis zur Sekundarstufe. Die Lehrperson kann die Wortliste und die Schwierigkeitsstufen dem Lernstand der Klasse anpassen. Das Spiel eignet sich für den Sprachunterricht, die Wortschatzarbeit und spielerische Wiederholungen in Gruppen.

## Spielanleitung

1. Die App am Laptop öffnen und eine eigene Wortliste eingeben oder einfügen.
2. Die gewünschten Spielarten (Zeichnen, Pantomime und/oder Erklären), die Zeit pro Runde, die Anzahl Spielfelder (8–64) und die Zahl der Gruppen (1–8) festlegen.
3. Auf **Spiel starten** klicken. Der QR-Code enthält die Einstellungen und die Wortliste für die Kartenansicht. Das iPad öffnet diese Ansicht beim Scannen des QR-Links.
4. Das Kind wählt auf dem iPad die Spielart, deren Symbol auf dem aktuellen Spielfeld steht, und deckt eine Karte auf. Die passende Aufgabe ist hervorgehoben. Bei einem unbekannten Wort kann das Kind eine neue Karte ziehen.
5. Die Lehrperson startet am Laptop den Timer. Das Kind stellt den Begriff dar, zeichnet oder erklärt ihn. Die Gruppe versucht, den Begriff zu erraten.
6. Bei einem richtig erratenen Begriff wählt die Lehrperson die auf der Karte angezeigte Punktzahl (3, 4 oder 5) und klickt auf **Richtig erraten**. Die Spielfigur rückt entsprechend viele Felder vor.
7. Die Gruppen wechseln sich ab. Wer zuerst das Ziel erreicht, gewinnt.

## Inhalte anpassen

Die Wortliste kann direkt in der App geändert werden: einen Begriff pro Zeile eingeben oder eine neue Liste einfügen.

Die App schätzt den Schwierigkeitsgrad anhand sprachlicher Merkmale, insbesondere der Wortlänge. Das ist eine einfache Heuristik und keine pädagogische Einstufung. Falls gewünscht, kann die Lehrperson die Punkte selbst festlegen, indem sie hinter dem Begriff einen senkrechten Strich und die Punktzahl ergänzt:

```text
Hund | 3
Schmetterling | 4
Gerechtigkeit | 5
```

Zeit, Kategorien, Spielfeldgrösse und Gruppenanzahl lassen sich vor jeder Partie neu einstellen. Wer die voreingestellte Wortliste dauerhaft austauschen möchte, kann in `index.html` den Inhalt des Textfelds mit der ID `words` bearbeiten.

## Technische Hinweise und QR-Code

Die gesamte App befindet sich in einer einzelnen HTML-Datei. Sie benötigt keine Installation, keine externen Bibliotheken zur Laufzeit, keine Anmeldung und keine Datenbank.

Die Kartenansicht auf dem iPad und die Spielfeldansicht am Laptop sind voneinander unabhängig. Die Kategorie wird am iPad entsprechend dem aktuellen Spielfeld gewählt. Die Lehrperson bedient die Punktevergabe und den Haupttimer am Laptop. Der optionale Timer auf dem iPad wird separat gestartet und ist nicht live synchronisiert.

Ist die App online veröffentlicht, erstellt sie einen QR-Link mit der Wortliste im URL-Fragment. Die Spielkonfiguration wird nicht an einen eigenen Server gesendet. Bei sehr langen Wortlisten kann stattdessen der erzeugte Link oder Spielcode kopiert werden. Beim lokalen Öffnen der HTML-Datei ohne Webadresse kann der Spielcode in der separat geöffneten Kartenansicht eingegeben werden.

Die App speichert keine Spielstände dauerhaft und fragt keine Namen ab. Der QR-Link enthält die eingegebene Wortliste: Deshalb keine personenbezogenen oder vertraulichen Inhalte eingeben.

## Veröffentlichung auf GitHub Pages

1. Ein neues öffentliches GitHub-Repository erstellen (z. B. `wortwerk`).
2. `index.html` und `README.md` in das Hauptverzeichnis laden.
3. Unter **Settings → Pages** die Quelle **Deploy from a branch** wählen.
4. Zweig `main` und Ordner `/ (root)` auswählen und speichern.

Nach der Veröffentlichung die angezeigte Webseiten-Adresse am Laptop öffnen. Der QR-Code eines gestarteten Spiels verwendet diese Adresse automatisch.

[Offizielle GitHub-Pages-Anleitung](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Erstellung

- Pädagogisches Konzept und Anforderungen: [Name ergänzen].
- Umsetzung und Weiterentwicklung mit KI-Unterstützung durch ChatGPT (OpenAI).

Die App enthält einen eingebetteten QR-Code-Encoder von Kazuhiko Arase (MIT-Lizenz; Lizenzhinweise in der HTML-Datei).
