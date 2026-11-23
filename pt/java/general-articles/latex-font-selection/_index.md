---
translation: true
template: /templates/_template-java.md
linktitle: Esquema de seleção de fontes
title: Esquema de seleção de fontes de LaTeX | Aspose.TeX para Java
weight: 60
url: /java/latex-font-selection/
keywords: LATEX, fontes de LaTeX, seleção de fontes de LaTeX, NFSS
description: Este artigo descreve brevemente o uso de fontes de LaTeX nos documentos de processamento. Também menciona métricas de fonte Tex e formas de personagens.
lastmod: "2026-11-23"
---

{{<section overview>}}


Ao processar o documento de origem, o sistema de tipógrafo de LaTeX não possui muito conhecimento sobre a fonte que está usando. Ele apenas calcula as posições dos caracteres, sem precisar conhecer formas. As informações mais cruciais necessárias são as caixas pretas dos caracteres *, que são definidas por suas larguras, alturas e profundidades. Essas dimensões são armazenadas em um arquivo externo separado, conhecido como um arquivo Tex Font Metric (`.tfm`) para cada fonte.

As capas de personagem entram em jogo mais tarde. Se um sistema de LaTeX produzir um arquivo `.dvi`, um programa *driver* combina dados de colocação de caracteres do arquivo` .dvi` com informações sobre formas de caracteres do arquivo `.pk` ou de descrições de esboço (como PostScript) para produzir a imagem do caractere no meio de saída. No entanto, outros sistemas de LaTeX como **pdf tex** ou **vtex** ignoram a produção de um arquivo `.dvi` e, em vez disso, geram diretamente **pdf** ou **PostScript** Saída. Nesse caso, as formas de caracteres são incorporadas quando o formatador correspondente produz a saída final.

## Esquema de seleção de fontes LaTeX

O LaTeX separa a tipografia lógica dos arquivos de fontes de baixo nível por meio do New Font Selection Scheme (NFSS). Em vez de inserir diretamente nomes específicos de arquivos de fontes em um documento, o LaTeX descreve cada tipo de letra usando cinco atributos independentes — codificação, família, série, forma e tamanho — e associa essas combinações a métricas de fontes externas (arquivos `.tfm`) e contornos de glifos durante a compilação. No Aspose.TeX para Java, o mecanismo Object TeX implementa essa arquitetura padrão de seleção nativamente em Java, permitindo alternar tipos de letra, configurar pacotes de fontes personalizados e resolver codificações sem exigir uma distribuição TeX externa.

### Como o NFSS resolve as fontes

Ao compor textos ou expressões matemáticas, o LaTeX avalia o estado atual dos atributos em duas etapas:

- Os comandos lógicos de alto nível (como `\textrm`, `\textbf`, `\textit` ou `\large`) modificam um atributo de fonte por vez, preservando os demais. Por exemplo, permitem alternar de uma espessura normal para negrito sem alterar a família de fontes ativa ou o tamanho em pontos.

- As tabelas de seleção de baixo nível associam a tupla resultante dos cinco atributos a uma fonte externa concreta por meio de arquivos de definição de fontes (`.fd`), carregando os dados métricos `.tfm` correspondentes na memória sempre que `\selectfont` é acionado.

### Principais tópicos abordados neste capítulo

Os guias desta seção avançam desde os comandos de formatação de texto de alto nível até os mecanismos internos de baixo nível do NFSS, a instalação de fontes personalizadas e os modelos de codificação de caracteres:

Fundamentos e atributos

- Entrada e saída — Explica como o LaTeX processa as codificações dos caracteres do código-fonte e associa os índices internos de glifos às codificações das fontes de saída durante a compilação.

- Características das fontes — Define os cinco atributos ortogonais das fontes NFSS (codificação, família, série, forma e tamanho) e explica como eles interagem para identificar um tipo de letra específico.

Tipografia padrão de documentos

- Fontes de texto LaTeX — Abrange os comandos e as declarações de alto nível utilizados para alternar entre famílias de fontes (`\textrm, \textsf, \texttt`), séries (`\textbf, \textmd`), formas (`\textit, \textsc, \textsl`) e tamanhos relativos no texto dos documentos.

- Fontes padrão do LaTeX — Detalha as famílias de fontes padrão Computer Modern, os pacotes de fontes convencionais e as convenções de dimensionamento de fontes disponíveis por padrão.

Controle de baixo nível e personalização

- Interface de baixo nível — Apresenta as primitivas diretas do NFSS (`\fontencoding, \fontfamily, \fontseries, \fontshape, \fontsize, \selectfont`) para a alternância programática de fontes dentro de macros e pacotes.

- Como configurar novas fontes — Explica passo a passo como registrar tipos de letra externos, criar arquivos de definição de fontes (`.fd`) e disponibilizar fontes personalizadas para documentos LaTeX.

- Modelo de codificação de caracteres — Descreve a arquitetura de codificação do LaTeX (`OT1, T1, TS1` e codificações matemáticas), bem como o funcionamento da substituição de glifos e da construção de acentos em diferentes codificações de fontes.