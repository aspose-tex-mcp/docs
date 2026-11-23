---
translation: true
template: /templates/_template-java.md
linktitle: Schéma de sélection des polices
title: Schéma de sélection des polices LaTeX
weight: 60
url: /java/latex-font-selection/
keywords: latex, polices latex, sélection de polices latex, nfss
description: L'article décrit l'utilisation des polices LaTeX dans le traitement des documents ainsi que les métriques et formes de caractères des polices TeX.
lastmod: "2026-11-23"
---

{{<section overview>}}


Lors du traitement du document source, le système de composition LaTeX n'a ​​pas beaucoup de connaissances sur la police qu'il utilise. Il calcule simplement les positions des personnages, sans avoir besoin de connaître les formes. Les informations les plus cruciales dont il a besoin sont les *boîtes noires* des personnages, qui sont définies par leurs largeurs, hauteurs et profondeurs. Ces dimensions sont stockées dans un fichier externe distinct appelé fichier de métrique de police TeX (`.tfm`) pour chaque police.

Les formes de personnages entrent en jeu plus tard. Si un système LaTeX produit un fichier `.dvi`, un programme *pilote* combine les données de placement des caractères du fichier `.dvi` avec des informations sur les formes de caractères du fichier `.pk` ou des descriptions de plan (telles que PostScript) pour produire l'image du personnage sur le support de sortie. Cependant, d'autres systèmes LaTeX comme **PDF TeX** ou **VTEX** contournent la production d'un fichier `.dvi` et génèrent directement une sortie **PDF** ou **PostScript**. Dans ce cas, les formes de caractères sont intégrées lorsque le formateur correspondant produit la sortie finale.

## Schéma de sélection des polices LaTeX

LaTeX sépare la typographie logique des fichiers de polices de bas niveau grâce au New Font Selection Scheme (NFSS). Au lieu d'intégrer directement des noms de fichiers de polices spécifiques dans un document, LaTeX décrit chaque police à l'aide de cinq attributs indépendants : encodage, famille, série, forme et taille, puis associe ces combinaisons à des métriques de polices externes (fichiers `.tfm`) et à des contours de glyphes lors de la compilation. Dans Aspose.TeX pour Java, le moteur Object TeX implémente nativement cette architecture standard de sélection en Java, ce qui vous permet de changer de police, de configurer des packages de polices personnalisés et de résoudre les encodages sans nécessiter de distribution TeX externe.

### Comment NFSS résout les polices

Lors de la composition de texte ou d'expressions mathématiques, LaTeX évalue l'état actuel des attributs en deux étapes :

- Les commandes logiques de haut niveau (telles que `\textrm`, `\textbf`, `\textit` ou `\large`) modifient un attribut de police à la fois tout en préservant les autres. Par exemple, elles permettent de passer d'une graisse normale à une graisse grasse sans modifier la famille de polices active ni la taille en points.

- Les tables de sélection de bas niveau associent le tuple résultant des cinq attributs à une police externe concrète via des fichiers de définition de police (`.fd`), en chargeant les données métriques `.tfm` correspondantes en mémoire chaque fois que `\selectfont` est déclenché.

### Principaux sujets abordés dans ce chapitre

Les guides de cette section progressent des commandes de mise en forme de texte de haut niveau aux mécanismes internes de NFSS, à l'installation de polices personnalisées et aux modèles d'encodage des caractères :

Principes fondamentaux et attributs

- Entrée et sortie — Explique comment LaTeX traite les encodages de caractères du code source et associe les indices internes des glyphes aux encodages des polices de sortie lors de la compilation.

- Caractéristiques des polices — Définit les cinq attributs orthogonaux des polices NFSS (encodage, famille, série, forme et taille) et explique comment ils interagissent pour identifier une police spécifique.

Typographie standard des documents

- Polices de texte LaTeX — Présente les commandes et déclarations de haut niveau utilisées pour changer les familles de polices (`\textrm, \textsf, \texttt`), les séries (`\textbf, \textmd`), les formes (`\textit, \textsc, \textsl`) et les tailles relatives dans le texte des documents.

- Polices LaTeX standard — Décrit les familles de polices Computer Modern par défaut, les packages de polices standard et les conventions de mise à l'échelle des tailles disponibles par défaut.

Contrôle de bas niveau et personnalisation

- Interface de bas niveau — Présente les primitives NFSS directes (`\fontencoding, \fontfamily, \fontseries, \fontshape, \fontsize, \selectfont`) permettant de changer de police par programmation au sein de macros et de packages.

- Comment configurer de nouvelles polices — Explique étape par étape comment enregistrer des polices externes, créer des fichiers de définition de police (`.fd`) et rendre les polices personnalisées disponibles dans les documents LaTeX.

- Modèle d'encodage des caractères — Décrit l'architecture d'encodage de LaTeX (`OT1, T1, TS1` et les encodages mathématiques), ainsi que le fonctionnement de la substitution des glyphes et de la construction des accents avec différents encodages de polices.