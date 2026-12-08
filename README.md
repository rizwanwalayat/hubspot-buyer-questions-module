# Buyer questions module (HubSpot CMS)

Live demo on HubSpot: https://248296463.hs-sites-na2.com/buyer-questions-module

A custom HubSpot CMS module for answering buyer questions and objections (pricing, privacy, security, devices) on product, industry and pricing pages.

What it does
- Editors add up to 20 question-and-answer pairs in the page editor, with no code. The repeater sorts by question text.
- Renders as native `<details>`/`<summary>`, so it is keyboard and screen-reader accessible with no JavaScript.
- Optionally outputs FAQPage JSON-LD built from the same fields, so the structured data always matches the visible text.
- The heading level is set per page (H2 or H3), so the page outline stays correct.

What it does not promise
- Since 2023 Google only shows FAQ rich results for a small set of authoritative government and health sites. The schema is here for entity clarity and for answer engines to parse the content, not for a rich-result guarantee.
- Use one FAQPage block per page. The toggle turns schema off on any extra instances.

Upload to a HubSpot portal
    npm install -g @hubspot/cli
    hs init
    hs upload buyer-questions.module <your-theme>/modules/buyer-questions.module
