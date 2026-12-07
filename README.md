# High on Smile: website

Website for High on Smile, a dental, oral surgery and facial aesthetics clinic in St. Thomas Mount, near Guindy, Chennai.

Design: light theme in the brand bronzes (Logo `#A77248`, Deep `#8A5A35`, Dark `#6F4628`, Espresso `#2E2117`, Mocha `#6E5F53`, Champagne `#D8BDA3`, Sand `#F1E6DA`, Ivory `#FBF7F2`, White), Manrope throughout, rounded cards and pill buttons. Transitions: first-visit loader, blur-in headlines, count-up numbers, sideways treatment cards (swipe on small screens) a before and after hover slider, a black patient-review strip with a curved drag carousel, treatments and clinic interior panels that each slide over the section before, and a contact panel that slides over the FAQs. By the owner's choice they also run when a visitor has "reduce motion" turned on. Logo files are in `logo/` (made from `Recived From Melwin/Logo-WorkFile.ai`). The design system in `../.claude/skills/high-on-smile-design/` still describes the earlier dark design. That earlier version of the site is saved in `../site-backup-dark-2026-11-27/`.

## Files

- `index.html`: homepage (hero, About HOS statement, treatment cards, clinic interior, numbers, Dr. Melwin, before and after, testimonials, Why HOS, FAQs, contact and booking)
- `dental.html`: Invisalign, implants, smile design in detail, plus all dental treatments
- `aesthetics.html`: facial aesthetic and skin treatments, with the safety note
- `styles.css`: all styles; colours, fonts and spacing are variables at the top
- `images/`: Dr. Melwin hero portraits (same pose, with and without mask, transparent background) and the clinic image behind the homepage hero
- `main.js`: mobile menu, loader and scroll transitions, the hero photo reveal, a water ripple on the clinic photo behind it, and the booking form (opens WhatsApp to the clinic)

## Patient reviews

Paste reviews into `../reviews/reviews.txt` (the format is explained at the top of the file), then run `python3 ../reviews/add-reviews.py`.

## Viewing

Serve the folder (for example `python3 -m http.server --directory site`) and open http://localhost:8000. Opening the files directly also works in most browsers.

## Before launch

- Replace every labelled photo frame with real photos (Dr. Melwin portrait, clinic interior, treatment rooms).
- Before and after: add genuine, unedited case photos only with each patient's written consent.
- Testimonials: replace the bracketed text with genuine patient reviews used with permission.
- Note: the NDC dental advertising advisory discourages testimonials and before/after photos. These sections are included at Dr. Melwin's request; he should confirm he is comfortable with them.
- Remove the `noindex` meta tag in each page head when the site goes live.
