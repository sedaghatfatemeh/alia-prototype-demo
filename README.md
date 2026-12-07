# Alia reference reconstruction

Static Persian RTL interactive prototype explicitly requested from the supplied image `1000034289 (1).png`. This reference supersedes the earlier open-ended corporate-only layout for this version. Desktop reproduces the header, hero, four services, projects with red inquiry panel, manufactured products, parts store, academy, sample feedback, red contact band and dark footer. Mobile reproduces the compact header/search, two-column services, horizontal product/project rows and fixed bottom navigation; the device frame in the reference is not part of the actual website.

The reference PNG is unchanged and used as a CSS/SVG image source for the illustration portions of the cards. Layout, text, controls and interaction are actual HTML/CSS/JavaScript, not a flattened screenshot. Vazirmatn is bundled locally with its SIL Open Font License. No dependencies or build are required.

Search, menu, carousel controls, item details, categories, local demo cart, inquiry validation/preview/edit and FAQ dialogs are interactive. Inquiry, identity and checkout are explicitly simulated. No data, files or messages are transmitted. No payment is made. Reference project/testimonial/product content is illustrative rather than evidence of real work, inventory, price or course publication.

This is a design prototype for a future WordPress implementation, not a WordPress theme. Existing Hamrah GPS surfaces are unrelated and unchanged.

Validation: `node reference-checks.mjs` verifies 1440/390/360 px RTL layouts, local font loading, menu, mobile carousel, request preview/edit, demo cart quantities, search and course details. Nine checks passed without runtime exceptions.
