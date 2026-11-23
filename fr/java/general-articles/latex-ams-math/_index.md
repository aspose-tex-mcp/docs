---
translation: true
template: /templates/_template-java.md
linktitle: Les packages LaTeX d'AMS
title: Construire des mathématiques avec les packages LaTeX d'AMS
weight: 40
url: /java/what-is-ams-latex/
keywords: ams-latex, ams latex, mathématiques du latex, formule de latex, latex ams, équation du latex, expression mathématique du latex
description: Cet article met en lumière ce qu'est AMS-LATEX et explique brièvement quand utiliser les packages fournis par AMS.
lastmod: "2026-11-23"
---

{{<section overview>}}


## Qu'est-ce que *AMS*-LATEX

Basic LaTeX dispose d'une gamme assez large de capacités pour composer du matériel mathématique dans des documents simples. Mais vous aurez peut-être besoin de quelque chose de plus lorsque des équations affichées complexes ou des structures mathématiques plus avancées sont souvent utilisées. Vous pouvez définir de nouvelles constructions de contrôles LaTeX (commandes et environnements) pour faciliter la saisie des formules, mais, fondamentalement, vous ne devriez pas le faire. Le package `amsmath` fourni par l'American Mathematical Society **(AMS)** rend le processus plus facile et plus cohérent pour vous. Il s'agit en fait du package principal de la collection, ***AMS*-LATEX**. Le matériel de ce chapitre est principalement dédié à ce package.

## Créer des formules mathématiques avec les packages LaTeX de l'AMS (AMS-LaTeX)

Bien que LaTeX standard traite efficacement les expressions mathématiques simples, les documents scientifiques complexes nécessitent souvent l'alignement d'équations sur plusieurs lignes, des matrices structurées, des opérateurs spécialisés et des ensembles de symboles étendus. Développé par l'American Mathematical Society (AMS), AMS-LaTeX fournit une collection standardisée de packages de macros — principalement `amsmath`, `amssymb` et `amsfonts` — qui élimine le besoin de créer des macros personnalisées ad hoc et garantit une typographie mathématique cohérente, de qualité professionnelle et adaptée aux publications scientifiques.

Dans Aspose.TeX pour Java, les principaux packages AMS-LaTeX sont directement intégrés au moteur Object TeX, ce qui vous permet de compiler des notations mathématiques avancées dans des applications Java sans installer de distributions TeX externes ni gérer les dépendances de packages tiers.

### Pourquoi utiliser AMS-LaTeX plutôt que les fonctionnalités mathématiques standard de LaTeX ?

Les environnements d'affichage mathématique standard de LaTeX, tels que `eqnarray`, présentent un espacement horizontal incohérent autour des opérateurs relationnels et un contrôle limité des retours à la ligne. Le chargement de `\usepackage{amsmath}` et de `\usepackage{amssymb}` enrichit la composition typographique mathématique grâce aux fonctionnalités suivantes :

- Des environnements d'équations sémantiques (`align, gather, multline, split`) avec alignement automatique des colonnes et numérotation flexible des étiquettes.

- Des environnements dédiés aux matrices (`pmatrix, bmatrix, vmatrix, smallmatrix`) qui éliminent la nécessité de définir manuellement les délimiteurs et les spécifications des colonnes.

- Des constructions composées et extensibles pour les indices sur plusieurs lignes, les accents superposés, les flèches horizontales avec légendes et la notation de l'arithmétique modulaire.

- Des familles de polices mathématiques et des catalogues de symboles étendus, notamment Blackboard Bold (`\mathbb`), Fraktur (`\mathfrak`) ainsi que des centaines de relations binaires, d'opérateurs et de flèches.

### Principaux sujets abordés dans ce chapitre

Les guides de cette section présentent l'architecture d'AMS-LaTeX et expliquent ses structures d'équations, ses contrôles de mise en page, ses polices mathématiques et ses ensembles de symboles :

- Fondamentaux et structures des équations

- Symboles composés, texte et contrôle précis de la mise en page

- Polices mathématiques et références des symboles