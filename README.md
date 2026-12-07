# Alia customer demo

Persian, right-to-left responsive prototype with a corporate-first homepage and independent shop and academy pages.

- `index.html`: engineering services, project inquiry, PCB assembly inquiry and consultation.
- `shop.html`: separate component shop presentation with local search and category filters.
- `academy.html`: independent learning presentation with sample course outlines.

Open `index.html` directly or serve this directory using any static server. GitHub Pages serves the root of the main branch; `.nojekyll` is retained.

Forms validate locally and show an editable preview. No request is sent or stored; selected attachment contents are neither read nor uploaded. Products, course outlines and illustrations are demo content. No real purchase, enrollment, price, lead time or company portfolio is claimed. This is a static design prototype, not an installed WordPress theme.

The December 7 redesign uses the original Alia logo supplied by the user, a burgundy accent (`#a20d24`), white/neutral surfaces, compact service columns and collaboration rows instead of large decorative cards. Vazirmatn variable font is bundled locally with its SIL Open Font License in `assets/OFL.txt`; no font CDN is required.

Logo source: https://aliaelectronics.com/wp-content/uploads/2025/08/dddee.png . The conceptual assembly image is reused from the original prototype (`81af912`); it is labeled as illustrative and is not a photograph of the company's production line.

All three pages were checked at 1440px, 390px and 360px widths. Fourteen browser checks passed, covering layout overflow, bundled font, original logo, compact hero, inquiry preview/edit, distinct project and assembly fields, mobile menu, shop filters, empty results and academy dialogs; no JavaScript runtime exceptions were recorded. HTTPS assets were blocked during the final browser run to verify the locally bundled assets remain usable without external services.

The previous prototype remains available in Git history.
