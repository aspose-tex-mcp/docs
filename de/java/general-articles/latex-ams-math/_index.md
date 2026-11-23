---
translation: true
template: /templates/_template-java.md
linktitle: Die LaTeX-Pakete von AMS
title: Erstellen Sie Mathematik mit den LaTeX-Paketen von AMS
weight: 40
url: /java/what-is-ams-latex/
keywords: ams-latex, ams latex, latex math, latex formel, latex ams, latex gleichung, latex math expression
description: Dieser Artikel beleuchtet, was AMS-LATEX ist, und erläutert kurz, wann die von AMS bereitgestellten Pakete verwendet werden sollten.
lastmod: "2026-11-23"
---

{{<section overview>}}


## Was ist *AMS*-LATEX?

Basic LaTeX verfügt über eine ziemlich breite Palette von Funktionen zum Setzen mathematischer Materialien in einfachen Dokumenten. Wenn jedoch häufig komplexe angezeigte Gleichungen oder komplexere mathematische Strukturen verwendet werden, benötigen Sie möglicherweise etwas mehr. Sie können neue LaTeX-Kontrollkonstrukte (Befehle und Umgebungen) definieren, um die Eingabe von Formeln zu vereinfachen, sollten dies aber grundsätzlich nicht tun. Das `amsmath`-Paket der American Mathematical Society **(AMS)** macht den Prozess für Sie einfacher und konsistenter. Es handelt sich tatsächlich um das Kernpaket der Sammlung, ***AMS*-LATEX**. Das Material in diesem Kapitel ist hauptsächlich diesem Paket gewidmet.

## Mathematik mit den LaTeX-Paketen der AMS erstellen (AMS-LaTeX)

Während Standard-LaTeX einfache mathematische Ausdrücke effektiv verarbeitet, erfordern komplexe wissenschaftliche Dokumente häufig die Ausrichtung mehrzeiliger Gleichungen, strukturierte Matrizen, spezialisierte Operatoren und erweiterte Symbolsammlungen. AMS-LaTeX wurde von der American Mathematical Society (AMS) entwickelt und bietet eine standardisierte Sammlung von Makropaketen – allen voran `amsmath`, `amssymb` und `amsfonts` –, die den Bedarf an individuellen Ad-hoc-Makros beseitigt und eine konsistente mathematische Typografie in Publikationsqualität gewährleistet.

In Aspose.TeX für Java sind die wichtigsten AMS-LaTeX-Pakete direkt in die Object-TeX-Engine integriert. Dadurch können Sie komplexe mathematische Notationen in Java-Anwendungen kompilieren, ohne externe TeX-Distributionen installieren oder Abhängigkeiten von Paketen anderer Anbieter verwalten zu müssen.

### Warum AMS-LaTeX anstelle der standardmäßigen LaTeX-Mathematikumgebung verwenden?

Standardmäßige LaTeX-Umgebungen für abgesetzte Formeln wie `eqnarray` weisen eine inkonsistente horizontale Abstandsregelung um Relationsoperatoren und eingeschränkte Möglichkeiten für den Zeilenumbruch auf. Das Laden von `\usepackage{amsmath}` und `\usepackage{amssymb}` erweitert die Möglichkeiten des mathematischen Satzes durch:

- Semantische Gleichungsumgebungen (`align, gather, multline, split`) mit automatischer Spaltenausrichtung und flexibler Nummerierung von Gleichungen.

- Spezielle Matrixumgebungen (`pmatrix, bmatrix, vmatrix, smallmatrix`), die manuelle Angaben zu Begrenzungszeichen und Spaltenspezifikationen überflüssig machen.

- Zusammengesetzte und erweiterbare Konstruktionen für mehrzeilige Indizes, übereinandergestapelte Akzente, horizontale Pfeile mit Beschriftungen und die Notation modularer Arithmetik.

- Erweiterte mathematische Schriftfamilien und Symbolsammlungen, darunter Blackboard Bold (`\mathbb`), Fraktur (`\mathfrak`) sowie Hunderte von binären Relationen, Operatoren und Pfeilen.

### Zentrale Themen dieses Kapitels

Die Anleitungen in diesem Abschnitt stellen die Architektur von AMS-LaTeX vor und führen durch die Gleichungsstrukturen, Layout-Steuerelemente, mathematischen Schriftarten und Symbolsammlungen:

- Grundlagen und Gleichungsstrukturen

- Zusammengesetzte Symbole, Text und präzise Layout-Steuerung

- Mathematische Schriftarten und Symbolreferenzen