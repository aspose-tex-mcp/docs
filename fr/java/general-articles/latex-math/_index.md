---
translation: true
template: /templates/_template-java.md
linktitle: Composition de formules mathématiques
title: Composition de formules mathématiques avec LaTeX standard
weight: 30
url: /java/latex-math/
keywords: latex, formules mathématiques au latex, mathématiques au latex, formule au latex, équation au latex, expression mathématique au latex
description: Cet article couvre brièvement l'idée de base de la création de formules mathématiques avec TeX. Il mentionne également LaTeX dans ce travail.
lastmod: "2026-11-23"
---

{{<section overview>}}

TeX est conçu pour pouvoir gérer des expressions mathématiques complexes. C'est également important, il est conçu de telle manière que la plupart de ces expressions soient faciles à saisir. L’idée générale est de composer une formule compliquée à partir de formules moins compliquées en les assemblant de manière simple. La complexité de telles combinaisons diminue à mesure que la formule se décompose jusqu'à ce que nous arrivions à certains éléments atomiques de la formule. Du point de vue du dactylographe, si vous pouvez taper des formules simples et les combiner en des formules plus grandes, vous pouvez gérer n'importe quelle formule. Et LaTeX, étant une macro-extension de TeX, rend encore plus facile la réalisation de certaines choses. Nous commencerons par des formules simples.

La composition typographique des expressions mathématiques est l'un des principaux atouts de LaTeX. Basé directement sur les algorithmes de composition typographique TeX de Donald Knuth, LaTeX vous offre un contrôle précis et programmable sur les expressions en ligne, les équations affichées sur plusieurs lignes, les délimiteurs de taille variable et les notations mathématiques spécialisées. Dans Aspose.TeX pour .NET, le moteur Object TeX traite nativement les environnements mathématiques standard de LaTeX et les packages mathématiques intégrés au sein des flux de travail .NET managés, sans nécessiter d'installation externe de TeX.

## Modes mathématiques : en ligne et en mode affiché

LaTeX sépare les notations mathématiques du texte courant en passant à des modes mathématiques dédiés, chacun appliquant des règles distinctes d'espacement, de police et de dimensionnement des opérateurs :

- Le mode mathématique en ligne affiche les formules directement dans une ligne de texte `($ ... $ ou \( ... \))`. Afin de préserver un interligne uniforme dans les paragraphes, LaTeX compresse les constructions de grande hauteur telles que les fractions, les limites et les bornes des sommes.

- Le mode mathématique affiché place les équations sur leur propre ligne centrée (`$$ ... $$, \[ ... \]` ou dans des environnements structurés tels que `equation` et `align`). Les opérateurs sont affichés en taille maximale et les limites sont positionnées correctement au-dessus et au-dessous des grands symboles.

## Principales fonctionnalités abordées dans ce chapitre

Les articles de cette section progressent de la syntaxe de base des formules aux réglages avancés de mise en page et aux références des symboles :

### Éléments de base et syntaxe

- Formules simples — Explique comment passer en mode mathématique, structurer des expressions algébriques de base et appliquer les opérateurs arithmétiques standard ainsi que les règles d'espacement.

- Indices et exposants (indices et indices) — Présente les indices d'un ou plusieurs caractères (`_` et `^`), les exposants imbriqués et l'ajout de limites aux opérateurs.

- Commandes LaTeX — Présente les séquences de contrôle, les arguments et les macros structurelles utilisées pour construire clairement des expressions mathématiques.

- Différents caractères dans les formules mathématiques — Décrit en détail la manière dont LaTeX gère les caractères italiques mathématiques, les lettres grecques, les alphabets calligraphiques et à double barre (`\mathcal`, `\mathbb`), ainsi que le texte droit à l'intérieur des équations.

### Structures composées et regroupement

- Fractions, coefficients binomiaux et styles mathématiques — Présente l'utilisation de `\frac`, `\binom`, des fractions continues et des modifications explicites de style (`\displaystyle`, `\textstyle`, `\scriptstyle`) pour contrôler la taille des éléments.

- Grands opérateurs — Présente les sommes (`\sum`), les intégrales (`\int`), les produits (`\prod`) et les règles de positionnement des limites dans les modes en ligne et affiché.

- Délimiteurs — Explique les parenthèses, les crochets, les accolades, les barres verticales et le redimensionnement automatique de la hauteur à l'aide de `\left` et `\right` (ainsi que les commandes de dimensionnement manuel telles que `\big` et `\Bigg`).

### Mise en page, alignement et références

- Ajustement précis des formules mathématiques — Montre comment ajuster l'espacement horizontal (`\,`, `\:`, `\;`, `\!`), empiler des symboles, couper les expressions longues sur plusieurs lignes et affiner l'alignement pour obtenir une composition typographique de qualité professionnelle.

- Équations affichées — Présente les blocs d'équations numérotés et non numérotés, les environnements d'alignement multiligne (`align`,` gather`, `split`) et les références croisées aux équations.

- Annexe : symboles et commandes mathématiques — Fournit un catalogue de référence rapide organisé par catégories, regroupant les opérateurs binaires, les relations, les flèches, les accents et les fonctions mathématiques standard.