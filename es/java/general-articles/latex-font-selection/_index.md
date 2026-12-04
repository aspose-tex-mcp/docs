---
translation: true
template: /templates/_template-java.md
linktitle: Esquema de selección de fuentes
title: Esquema de selección de fuentes LaTeX
weight: 60
url: /java/latex-font-selection/
keywords: LaTeX, fuentes de LaTeX, selección de fuentes de LaTeX, nfss, tamaño de letra en latex
description: Este artículo describe el uso de fuentes LaTeX en el procesamiento de documentos y menciona las métricas de las fuentes TeX y las formas de los caracteres.
lastmod: "2026-11-23"
---

{{<section overview>}}


Mientras procesa el documento fuente, el sistema de composición tipográfica LaTeX no tiene mucho conocimiento sobre la fuente que está utilizando. Simplemente calcula las posiciones de los personajes, sin necesidad de conocer formas. La información más importante que requiere son los *cuadros negros* de los caracteres, que están definidos por su ancho, alto y profundidad. Estas dimensiones se almacenan en un archivo externo separado conocido como archivo de métrica de fuente TeX (`.tfm`) para cada fuente.

Los capítulos de los personajes entran en juego más tarde. Si un sistema LaTeX produce un archivo `.dvi`, un programa *controlador* combina datos de ubicación de caracteres del archivo `.dvi` con información sobre las formas de los caracteres del archivo `.pk` o de descripciones de esquema (como PostScript) para producir la imagen del personaje en el medio de salida. Sin embargo, otros sistemas LaTeX como **PDF TeX** o **VTEX** omiten la producción de un archivo `.dvi` y en su lugar generan directamente salidas **PDF** o **PostScript**. En ese caso, las formas de los caracteres se incrustan cuando el formateador correspondiente produce el resultado final.

## Esquema de selección de fuentes de LaTeX

LaTeX separa la tipografía lógica de los archivos de fuentes de bajo nivel mediante el New Font Selection Scheme (NFSS). En lugar de codificar directamente nombres de archivos de fuentes específicos en un documento, LaTeX describe cada tipo de letra mediante cinco atributos independientes: codificación, familia, serie, forma y tamaño, y asigna estas combinaciones a métricas de fuentes externas (archivos `.tfm`) y contornos de glifos durante la compilación. En Aspose.TeX para Java, el motor Object TeX implementa esta arquitectura de selección estándar de forma nativa en Java, lo que permite cambiar tipos de letra, configurar paquetes de fuentes personalizados y resolver codificaciones sin necesidad de una distribución TeX externa.

### Cómo resuelve NFSS las fuentes

Al componer texto o expresiones matemáticas, LaTeX evalúa el estado actual de los atributos en dos etapas:

- Los comandos lógicos de alto nivel (como `\textrm`, `\textbf`, `\textit` o `\large`) modifican un atributo de fuente a la vez, preservando los demás. Por ejemplo, permiten cambiar de un grosor normal a negrita sin alterar la familia tipográfica activa ni el tamaño de la fuente.

- Las tablas de selección de bajo nivel asignan la tupla resultante de cinco atributos a una fuente externa concreta mediante archivos de definición de fuentes (`.fd`), cargando en memoria los datos métricos `.tfm` correspondientes cada vez que se ejecuta `\selectfont`.

### Temas principales de este capítulo

Las guías de esta sección avanzan desde los comandos de formato de texto de alto nivel hasta los mecanismos internos de NFSS, la instalación de fuentes personalizadas y los modelos de codificación de caracteres:

Fundamentos y atributos

- Entrada y salida — Explica cómo LaTeX procesa las codificaciones de caracteres del código fuente y asigna los índices internos de glifos a las codificaciones de las fuentes de salida durante la compilación.

- Características de las fuentes — Define los cinco atributos ortogonales de las fuentes NFSS (codificación, familia, serie, forma y tamaño) y explica cómo interactúan para identificar un tipo de letra específico.

Tipografía estándar de documentos

- Fuentes de texto de LaTeX — Abarca los comandos y las declaraciones de alto nivel utilizados para cambiar las familias tipográficas (`\textrm, \textsf, \texttt`), las series (`\textbf, \textmd`), las formas (`\textit, \textsc, \textsl`) y los tamaños relativos en el texto de los documentos.

- Fuentes estándar de LaTeX — Detalla las familias tipográficas predeterminadas de Computer Modern, los paquetes de fuentes estándar y las convenciones de escalado de tamaño disponibles de forma predeterminada.

Control de bajo nivel y personalización

- Interfaz de bajo nivel — Presenta las primitivas NFSS directas (`\fontencoding, \fontfamily, \fontseries, \fontshape, \fontsize, \selectfont`) para cambiar fuentes mediante programación dentro de macros y paquetes.

- Cómo configurar nuevas fuentes — Explica paso a paso cómo registrar tipos de letra externos, crear archivos de definición de fuentes (`.fd`) y hacer que las fuentes personalizadas estén disponibles en los documentos LaTeX.

- Modelo de codificación de caracteres — Describe la arquitectura de codificación de LaTeX (`OT1, T1, TS1` y las codificaciones matemáticas), así como el funcionamiento de la sustitución de glifos y la construcción de acentos en diferentes codificaciones de fuentes.