# GEDCOM Files ~ Read Me

Family tree exports from the online services, named by export date, in [2025/](2025/) and [2026/](2026/). These are source files and stay exactly as exported.

The master tree, which I maintain by hand, is [armour-genealogy.ged](armour-genealogy.ged).

## Master tree

* [armour-genealogy.ged](armour-genealogy.ged) ~ GEDCOM 5.5.1, UTF-8 ~ one person for each Wiki biography (66), plus 10 people needed to connect them, plus 47 brothers and sisters of my ancestors with placeholder Wiki pages (facts from Geni only, each with a NOTE saying so), plus 102 people from the Kudashev tree below, also with placeholder Wiki pages (facts from Ferrand and the descendant chart only; the living by name only), plus 41 husbands, wives and children found by web research on 23 December 2026, without Wiki pages (each with a NOTE naming its source and saying it is not checked); two of the placeholders, Mathilda and Melitina, were merged that day as one woman, so 266 people and 98 families in all ~ facts taken from the biographies, each person cited to their Wiki page and given a `REFN` of `TYPE Wiki` naming their Wiki folder (the GEDCOM Viewer uses it for biography links), with notes where sources disagree ~ living people by name only ~ [open in Topola](https://pewu.github.io/topola-viewer/#/view?url=https://theo-armour.github.io/genealogy/GEDCOM-files/armour-genealogy.ged)

It's one undated file, updated in place; git keeps the earlier versions. Started 22 November 2026.

**Keeping it in step with the Wiki.** Every person with a Wiki biography is in the master tree, with a line naming their Wiki folder:

```text
1 REFN Maria-Sergeyevna-Kudasheva-1896-1990
2 TYPE Wiki
```

When a biography is added, add the person to the tree with this line, and give the biography a `🌳 [See in the GEDCOM Viewer](https://theo-armour.github.io/gedcom-viewer/viewers/family-tree-2d.html#wiki=<folder>)` line just below the page title, as the others have. When a Wiki folder is renamed, change the line to match. The GEDCOM Viewer uses it to link people to their biographies, even when the tree's years differ from the folder name. `REFN` is a standard GEDCOM tag, so other programs keep it, showing it at most as a reference number.

## Kudashev tree from Ferrand

* [kudashev-ferrand.ged](kudashev-ferrand.ged) ~ GEDCOM 5.5.1, UTF-8 ~ 134 people and 67 families, from two documents only: Jacques Ferrand's chapter on the family ([koudachev-geneology.pdf](https://koudacheff.github.io/documents/koudachev-geneology.pdf)) and the [descendant chart of Daniel Kudashev](https://koudacheff.github.io/documents/images/Arbre%20de%20descendance%20D.%20Kudashev%2012.08.10-cropped.png) ~ made for importing to Geni, Ancestry or MyHeritage ~ every person and family cites its page ~ the 32 people who are also in my master tree have its names, dates and places, each marked with a note; where it disagrees with the documents (five people), its record comes first and the document's follows ~ living people included, with the dates Ferrand gives ~ made 22 December 2026

## Start here

* [GEDCOM Viewer](https://theo-armour.github.io/gedcom-viewer/viewers/family-tree-2d.html) ~ my viewer: opens the master tree (the exports below are left out, since they hold details of living people), links people to their Wiki pages and shows the biographies ~ source in its own repo, [theo-armour/gedcom-viewer](https://github.com/theo-armour/gedcom-viewer)
* [0-gedcom.md](0-gedcom.md) ~ notes and links on the GEDCOM format, and the viewer I like

## Exports

* [2026-12-22-export-geni/export-Ancestors.ged](2026/2026-12-22-export-geni/export-Ancestors.ged) ~ Geni, ancestors ~ 2,532 people, the most the export form offered, so probably cut off there ~ against 2,376 in August 2025
* [2026-12-22-export-geni/export-BloodTree.ged](2026/2026-12-22-export-geni/export-BloodTree.ged) ~ Geni, blood tree ~ 2,532 people, against 2,160 in August 2025
* [2025-08-30-export-geni/export-Ancestors.ged](2025/2025-08-30-export-geni/export-Ancestors.ged) ~ Geni, ancestors
* [2025-08-18-export-geni/export-BloodTree.ged](2025/2025-08-18-export-geni/export-BloodTree.ged) ~ Geni, blood tree
* [2025-08-18-myheritage-armour.ged](2025/2025-08-18-myheritage-armour.ged) ~ MyHeritage
* [2025-08-18-armour-ferte.ged](2025/2025-08-18-ancestry-armour-fert%C3%A9/2025-08-18-armour-ferte.ged) ~ Ancestry
* [2025-08-28-matthew-family-tree.ged](2025/2025-08-28-matthew-family-tree.ged) ~ from Matthew ~ see [fiverr/](../Online-Genealogy/fiverr/)
* [2025-08-23-carley-armour-family-tree.ged](2025/2025-08-23-carley-armour-family-tree.ged) ~ from Jeff Carley ~ see [fiverr/](../Online-Genealogy/fiverr/)

The Ancestry export is also kept as downloaded, in [2025-08-18-ancestry-armour-ferté.zip](2025/2025-08-18-ancestry-armour-fert%C3%A9.zip). The unzipped file was renamed from `Armour - Ferté.ged` and differs from the zipped one only in its line endings.
