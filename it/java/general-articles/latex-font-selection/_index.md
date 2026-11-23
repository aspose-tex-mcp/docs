---
translation: true
template: /templates/_template-java.md
linktitle: Schema di selezione dei caratteri
title: Schema di selezione dei caratteri in LaTeX
weight: 60
url: /java/latex-font-selection/
keywords: Font in LaTeX, LaTeX, selezione dei caratteri in LaTeX, NFSS
description: Questo articolo descrive brevemente l'uso dei caratteri in LaTeX nei documenti di elaborazione. Menta anche le metriche dei font Tex e le forme dei personaggi.
lastmod: "2026-11-23"
---

{{<section overview>}}


Durante l'elaborazione del documento di origine, il sistema di composizione in LaTeX non ha molte conoscenze sul carattere che sta utilizzando. Calcola solo le posizioni dei personaggi, senza dover conoscere le forme. Le informazioni più cruciali che richiedono sono le scatole nere *black boxes*, che sono definite dalle loro larghezze, altezze e profondità. Queste dimensioni sono archiviate in un file esterno separato noto come file di font tex (`.tfm`) per ciascun carattere.

Le cappelle del personaggio entrano in gioco più tardi. Se un sistema in LaTeX produce un file `.dvi`, un programma * driver * combina i dati di posizionamento dei caratteri dal file` .dvi` con informazioni sulle forme dei caratteri dal file `.pk` o dalle descrizioni del contorno (come PostScript) per produrre l'immagine dei caratteri sul mezzo di output. Tuttavia, altri sistemi in LaTeX come **pdf tex** o **vtex** bypassano la produzione di un file `.dvi` e generano invece direttamente **pdf** o **postcast** output. In tal caso, le forme del personaggio sono incorporate quando il formatter corrispondente produce l'output finale.

## Schema di selezione dei caratteri LaTeX

LaTeX separa la tipografia logica dai file dei caratteri di basso livello tramite il New Font Selection Scheme (NFSS). Invece di specificare direttamente i nomi dei file dei caratteri all'interno di un documento, LaTeX descrive ogni carattere tipografico utilizzando cinque attributi indipendenti: codifica, famiglia, serie, forma e dimensione, e associa queste combinazioni a metriche dei caratteri esterni (file `.tfm`) e ai contorni dei glifi in fase di compilazione. In Aspose.TeX per Java, il motore Object TeX implementa nativamente questa architettura standard di selezione in Java, consentendo di cambiare caratteri tipografici, configurare pacchetti di caratteri personalizzati e risolvere le codifiche senza richiedere una distribuzione TeX esterna.

### Come NFSS risolve i caratteri

Durante la composizione di testo o formule matematiche, LaTeX valuta lo stato corrente degli attributi in due fasi:

- I comandi logici di alto livello (come `\textrm`, `\textbf`, `\textit` o `\large`) modificano un attributo del carattere alla volta, preservando gli altri. Ad esempio, consentono di passare da un peso normale a uno grassetto senza modificare la famiglia di caratteri attiva o la dimensione in punti.

- Le tabelle di selezione di basso livello associano la tupla risultante dei cinque attributi a un carattere esterno concreto tramite i file di definizione dei caratteri (`.fd`), caricando in memoria i dati metrici `.tfm` corrispondenti ogni volta che viene attivato `\selectfont`.

### Argomenti principali trattati in questo capitolo

Le guide di questa sezione procedono dai comandi di formattazione del testo di alto livello ai meccanismi interni di NFSS, all'installazione di caratteri personalizzati e ai modelli di codifica dei caratteri:

Fondamenti e attributi

- Input e output — Spiega come LaTeX elabora le codifiche dei caratteri del codice sorgente e associa gli indici interni dei glifi alle codifiche dei caratteri di output durante la compilazione.

- Caratteristiche dei caratteri — Definisce i cinque attributi ortogonali dei caratteri NFSS (codifica, famiglia, serie, forma e dimensione) e spiega come interagiscono per identificare uno specifico carattere tipografico.

Tipografia standard dei documenti

- Caratteri di testo LaTeX — Descrive i comandi e le dichiarazioni di alto livello utilizzati per cambiare le famiglie di caratteri (`\textrm, \textsf, \texttt`), le serie (`\textbf, \textmd`), le forme (`\textit, \textsc, \textsl`) e le dimensioni relative nel testo dei documenti.

- Caratteri standard LaTeX — Descrive le famiglie di caratteri predefinite di Computer Modern, i pacchetti di caratteri standard e le convenzioni di ridimensionamento disponibili per impostazione predefinita.

Controllo di basso livello e personalizzazione

- Interfaccia di basso livello — Introduce le primitive NFSS dirette (`\fontencoding, \fontfamily, \fontseries, \fontshape, \fontsize, \selectfont`) per il cambio programmatico dei caratteri all'interno di macro e pacchetti.

- Come configurare nuovi caratteri — Illustra passo dopo passo come registrare caratteri tipografici esterni, creare file di definizione dei caratteri (`.fd`) e rendere disponibili i caratteri personalizzati nei documenti LaTeX.

- Modello di codifica dei caratteri — Descrive l'architettura di codifica di LaTeX (`OT1, T1, TS1` e le codifiche matematiche), nonché il funzionamento della sostituzione dei glifi e della composizione degli accenti con diverse codifiche dei caratteri.