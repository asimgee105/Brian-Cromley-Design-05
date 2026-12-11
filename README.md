# Brian Cromley — Executive Brand Experience Design 06

A complete static front-end approval concept for Brian Cromley’s personal website, built with semantic HTML, CSS and vanilla JavaScript. This revision replaces the walking character animation with a stationary executive portrait set inside a cinematic XAB Club / Vortex-inspired stage and rebuilds the Stories, Events & Media section with a visible media-theatre visual.

## Run locally

1. Extract the ZIP.
2. Open a terminal in this folder.
3. Run `python -m http.server 8000`.
4. Visit `http://localhost:8000`.

Use a local HTTP server rather than opening pages with `file://` so local navigation and browser APIs behave consistently.

## Main pages

- `index.html` — static executive portrait hero, cinematic digital globe, XAB/Vortex brand objects, awards rail and redesigned media showcase
- `about.html` — personal journey, vision, leadership philosophy and recognition
- `business.html` — XAB Club / XRP concepts and a Vortex brand-information placeholder pending official owner materials
- `how-it-works.html` — educational steps, wallets, security and tutorial slots
- `success-stories.html` — milestones, community achievements, testimonials and the redesigned media-archive hero
- `join.html` — community information and referral / QR placeholders
- `contact.html` — contact form demo, FAQs and support interface
- `legal/` — privacy, terms and risk-disclosure drafts

## Design direction

- Obsidian black and midnight navy, electric blue / cyan, platinum and champagne-gold accents.
- Stationary Brian portrait with a subtle settle-in and restrained float; **there is no walk-in animation or walking sprite**.
- Cinematic XAB Club / Vortex stage background, digital globe, orbit rings, podium light and brand chips.
- A redesigned Stories, Events & Media showcase with an actual visual panel, category tiles and a clear illustrative-preview label.
- Fluid layouts for mobile, tablet, desktop, ultrawide and 4K viewports.

## Motion system

The shared `site.js` reveal system animates marked sections as they enter the viewport and reverses them when they leave, so the effects can replay while scrolling both down and up. The executive stage uses independent ambient motion on the globe, orbital rings, light sweep and portrait settle. `prefers-reduced-motion` is respected.

## Approval-stage limitations

Forms, chatbot, video controls, referral URL and QR are demo/placeholders. No information is sent or stored. The Stories / Media art is an illustrative design visual, not proof of a real XAB event or testimonial; replace it with owner-approved event photographs and actual media before launch. Real business features, fees, packages, social links, WhatsApp, email, referral URL and QR destination need owner-provided current details.

Achievement labels in the supplied artwork (10X Diamond Executive, 2X Blue Diamond Executive and Worldwide First) remain subject to confirmation. Replace or approve them before launch. No invented member counts, earnings, results or testimonials are included.

## Responsive and display

CSS includes responsive breakpoints and wide-screen scaling for 4K / ultrawide viewports. This is responsive front-end source, not a guarantee of native 4K photographic assets; actual rendering should still be checked in target browsers and devices before production.
