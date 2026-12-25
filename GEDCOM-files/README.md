# GEDCOM Files ~ Read Me

My master family tree, and notes on the exports it draws on. The exports themselves are private: see [Exports](#exports).

The master tree, which I maintain by hand, is [armour-genealogy.ged](armour-genealogy.ged).

## Master tree

* [armour-genealogy.ged](armour-genealogy.ged) ~ GEDCOM 5.5.1, UTF-8 ~ one person for each Wiki biography (66), plus 10 people needed to connect them, plus 47 brothers and sisters of my ancestors with placeholder Wiki pages (facts from Geni only, each with a NOTE saying so), plus 102 people from the Kudashev tree below, also with placeholder Wiki pages (facts from Ferrand and the descendant chart only; the living by name only), plus 41 husbands, wives and children found by web research on 23 December 2026, without Wiki pages (each with a NOTE naming its source and saying it is not checked), plus Marion Scheinberger-Koudacheff, and her mother and grandfather to connect her, added 24 December 2026; two of the placeholders, Mathilda and Melitina, were merged on 23 December as one woman, so 271 people and 102 families in all ~ facts taken from the biographies, each person cited to their Wiki page and given a `REFN` of `TYPE Wiki` naming their Wiki folder (the GEDCOM Viewer uses it for biography links), with notes where sources disagree ~ living people by name only ~ [open in Topola](https://pewu.github.io/topola-viewer/#/view?url=https://theo-armour.github.io/genealogy/GEDCOM-files/armour-genealogy.ged)

It's one undated file, updated in place; git keeps the earlier versions. Started 22 November 2026.

**Keeping it in step with the Wiki.** Every person with a Wiki biography is in the master tree, with a line naming their Wiki folder:

```text
1 REFN Maria-Sergeyevna-Kudasheva-1896-1990
2 TYPE Wiki
```

When a biography is added, add the person to the tree with this line, and give the biography a `🌳 [See in the GEDCOM Viewer](https://theo-armour.github.io/gedcom-viewer/viewers/family-tree-2d.html#wiki=<folder>)` line just below the page title, as the others have. When a Wiki folder is renamed, change the line to match. The GEDCOM Viewer uses it to link people to their biographies, even when the tree's years differ from the folder name. `REFN` is a standard GEDCOM tag, so other programs keep it, showing it at most as a reference number.

## Kudashev tree from Ferrand

* ➡️ **Moved.** `kudashev-ferrand.ged` is now [kudashev-genealogy.ged](https://koudacheff.github.io/#GEDCOM-files/README.md) in the Koudacheff family repo, since 2026-12-23. The dated copy of 22 December is kept privately, since it holds details of living people

## Start here

* [GEDCOM Viewer](https://theo-armour.github.io/gedcom-viewer/viewers/family-tree-2d.html) ~ my viewer: opens the master tree (the exports are left out, since they hold details of living people), links people to their Wiki pages and shows the biographies ~ source in its own repo, [theo-armour/gedcom-viewer](https://github.com/theo-armour/gedcom-viewer)
* [0-gedcom.md](0-gedcom.md) ~ notes and links on the GEDCOM format, and the viewer I like

## Exports

The family tree exports from the online services hold details of living people, so since 2026-12-24 they are kept privately and are no longer in this repo. Biographies that cite a file in `GEDCOM-files/2025/` or `GEDCOM-files/2026/` mean these. They stay exactly as exported.

* `2026-12-22-export-geni/export-Ancestors.ged` ~ Geni, ancestors ~ 2,532 people, the most the export form offered, so probably cut off there ~ against 2,376 in August 2025
* `2026-12-22-export-geni/export-BloodTree.ged` ~ Geni, blood tree ~ 2,532 people, against 2,160 in August 2025
* `2025-08-30-export-geni/export-Ancestors.ged` ~ Geni, ancestors
* `2025-08-18-export-geni/export-BloodTree.ged` ~ Geni, blood tree
* `2025-08-18-myheritage-armour.ged` ~ MyHeritage
* `2025-08-18-armour-ferte.ged` ~ Ancestry ~ also kept as downloaded, in a zip
* `2025-08-28-matthew-family-tree.ged` ~ from Matthew
* `2025-08-23-carley-armour-family-tree.ged` ~ from Jeff Carley
