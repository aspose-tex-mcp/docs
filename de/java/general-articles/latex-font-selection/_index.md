---
translation: true
template: /templates/_template-java.md
linktitle: Schriftartenauswahlschema
title: Auswahlschema für LaTeX-Schriftarten
weight: 60
url: /java/latex-font-selection/
keywords: Latex, Latex-Schriftarten, Auswahl von Latex-Schriftarten, NFSS
description: Lernen Sie die Verwendung von LaTeX-Schriftarten bei der Verarbeitung von Dokumenten. Außerdem werden TeX-Schriftartmetriken und Zeichenformen erwähnt.
lastmod: "2026-11-23"
---

{{<section overview>}}


Während der Verarbeitung des Quelldokuments hat das LaTeX-Satzsystem keine großen Kenntnisse über die verwendete Schriftart. Es berechnet lediglich die Positionen der Zeichen, ohne dass Formen bekannt sein müssen. Die wichtigsten Informationen, die es benötigt, sind die *Blackboxes* der Zeichen, die durch ihre Breite, Höhe und Tiefe definiert werden. Diese Abmessungen werden für jede Schriftart in einer separaten externen Datei gespeichert, die als TeX-Font-Metrikdatei (`.tfm`) bezeichnet wird.

Die Charakter-Chaps kommen später ins Spiel. Wenn ein LaTeX-System eine `.dvi`-Datei erstellt, kombiniert ein *Treiber*-Programm Zeichenplatzierungsdaten aus der `.dvi`-Datei mit Informationen über Zeichenformen aus der `.pk`-Datei oder aus Gliederungsbeschreibungen (wie PostScript). Erzeugen Sie das Zeichenbild auf dem Ausgabemedium. Andere LaTeX-Systeme wie **PDF TeX** oder **VTEX** umgehen jedoch die Erstellung einer `.dvi`-Datei und generieren stattdessen direkt eine **PDF**- oder **PostScript**-Ausgabe. In diesem Fall werden die Zeichenformen eingebettet, wenn der entsprechende Formatierer die endgültige Ausgabe erzeugt.

## LaTeX-Schriftartenauswahlschema

LaTeX trennt die logische Typografie von den Schriftdateien auf niedriger Ebene mithilfe des New Font Selection Scheme (NFSS). Anstatt bestimmte Schriftdateinamen fest in einem Dokument zu hinterlegen, beschreibt LaTeX jede Schriftart anhand von fünf unabhängigen Attributen – Kodierung, Familie, Schriftschnitt, Form und Größe – und ordnet diese Kombinationen zur Kompilierungszeit externen Schriftmetriken (`.tfm`-Dateien) und Glyphenumrissen zu. In Aspose.TeX für Java implementiert die Object-TeX-Engine diese standardisierte Auswahlarchitektur nativ in Java. Dadurch können Sie Schriftarten wechseln, benutzerdefinierte Schriftpakete konfigurieren und Kodierungen auflösen, ohne eine externe TeX-Distribution zu benötigen.

### Wie NFSS Schriftarten auflöst

Beim Setzen von Text oder mathematischen Formeln wertet LaTeX den aktuellen Attributstatus in zwei Schritten aus:

- Übergeordnete logische Befehle (wie `\textrm`, `\textbf`, `\textit` oder `\large`) ändern jeweils ein Schriftattribut, während die übrigen unverändert bleiben – beispielsweise den Wechsel von normaler zu fetter Schrift, ohne die aktive Schriftfamilie oder Schriftgröße zu beeinflussen.

- Auswahltabellen auf niedriger Ebene ordnen das resultierende Tupel aus fünf Attributen mithilfe von Font-Definition-Dateien (`.fd`) einer konkreten externen Schriftart zu. Dabei werden die entsprechenden `.tfm`-Metrikdaten bei jedem Aufruf von `\selectfont` in den Arbeitsspeicher geladen.

### Zentrale Themen dieses Kapitels

Die Anleitungen in diesem Abschnitt führen von übergeordneten Textformatierungsbefehlen über die internen NFSS-Mechanismen und die Installation benutzerdefinierter Schriftarten bis hin zu den Modellen der Zeichenkodierung:

Grundlagen und Attribute

- Ein- und Ausgabe — Erläutert, wie LaTeX Zeichenkodierungen des Quelltexts verarbeitet und interne Glyphenindizes während der Kompilierung den Ausgabeschriftkodierungen zuordnet.

- Schriftmerkmale — Definiert die fünf voneinander unabhängigen NFSS-Schriftattribute (Kodierung, Familie, Schriftschnitt, Form und Größe) und erläutert, wie sie zusammenwirken, um eine bestimmte Schriftart zu identifizieren.

Standardtypografie in Dokumenten

- LaTeX-Textschriften — Behandelt die übergeordneten Befehle und Deklarationen zum Wechseln von Schriftfamilien (`\textrm, \textsf, \texttt`), Schriftschnitten (`\textbf, \textmd`), Schriftformen (`\textit, \textsc, \textsl`) und relativen Schriftgrößen im Fließtext eines Dokuments.

- Standard-LaTeX-Schriften — Beschreibt die standardmäßigen Schriftfamilien von Computer Modern, gängige Schriftpakete und die standardmäßig verfügbaren Konventionen zur Skalierung von Schriftgrößen.

Steuerung auf niedriger Ebene und Anpassung

- Low-Level-Schnittstelle — Führt die direkten NFSS-Grundbefehle (`\fontencoding, \fontfamily, \fontseries, \fontshape, \fontsize, \selectfont`) ein, mit denen sich Schriftarten innerhalb von Makros und Paketen programmatisch wechseln lassen.

- Einrichten neuer Schriftarten — Erläutert Schritt für Schritt, wie externe Schriftarten registriert, Font-Definition-Dateien (`.fd`) erstellt und benutzerdefinierte Schriften für LaTeX-Dokumente verfügbar gemacht werden.

- Modell für Zeichenkodierungen — Beschreibt die Kodierungsarchitektur von LaTeX (`OT1, T1, TS1` und mathematische Kodierungen) sowie die Funktionsweise von Glyphenersetzung und Akzentkonstruktion bei verschiedenen Schriftkodierungen.