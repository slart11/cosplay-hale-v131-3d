# Cosplay-hale V131 – Interaktiv 3D-visning

Interaktiv 3D-visning i nettleseren (Three.js + `@pixiv/three-vrm`) som viser **Cosplay-hale V131** (fleksibel TPU-hale med like ribbeprofiler og integrert beltefeste) i eksakt **1:1 fysisk printstørrelse** montert på 3D-figurer med menneskelig referansehøyde.

## Live visning (GitHub Pages)
* **Enkeltvisning:** https://slart11.github.io/cosplay-hale-v131-3d/
* **Side om side (165 / 175 / 192 cm):** https://slart11.github.io/cosplay-hale-v131-3d/sammenligning.html

## Funksjoner
* **1:1 fysisk målestokk:** Halen vises i nøyaktig CAD-/printstørrelse (`56 cm` buelengde, `11,5 × 9,5 cm` beltefeste, `5 cm` ribbebredde) mot figurer skalert til **165 cm** (Sendagaya) og **175 cm** (Sakurada).
* **Sanntids TPU-animasjon:** Veksle mellom *Sidesving*, *Løft* og *Pause* mens beltefestet sitter fast i korsryggen.
* **3D-høydemåler:** Viser eksakt avstand fra gulv (`0 cm`) til halerot (kan slås av og på).
* **Side-om-side-sammenligning:** Sammenlign 165 cm, 175 cm og 192 cm (original høyde) med identisk 1:1-hale.

## Filer
* `index.html` – Enkeltvisning (Sendagaya 165 cm / Sakurada 175 cm)
* `sammenligning.html` – Side-om-side høydesammenligning
* `tail_v131.json` – V131-halegeometri (`TPU_01–03` + `Beltefeste_integrert`) og ryggsøylekurve
* `avatars/` – VRM-figurer (`Sendagaya_Shibu.vrm`, `Sakurada_Fumiriya.vrm`)
