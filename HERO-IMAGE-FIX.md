# Hero image visibility fix

This update addresses the Home page hero on standard laptop and desktop viewports, especially 1366×768 and 1440×900.

## What changed
- Reduced the hero stage height on short desktop viewports so it no longer pushes the portrait below the first-screen composition.
- Kept Brian's portrait in `object-fit: contain` with centered bottom alignment, preserving the full transparent image instead of cropping it.
- Rebalanced the Home hero columns and heading size to prevent the name from colliding with the portrait stage.
- Tightened CTA spacing and moved the achievement rail lower without covering the portrait.
- Added a separate compact rule for shorter laptop screens.

## Apply the update
1. Replace the previous Design 06 folder with this package, or copy the updated `assets/css/design-06.css` over the existing file.
2. Keep the `assets/images/brian-portrait.webp` and other image assets in their original relative paths.
3. Open the local website and hard-refresh with `Ctrl + F5` so the browser reloads the updated CSS.

The screenshot supplied by the owner shows a first-screen visibility issue; CSS/source validation was performed, but browser visual QA could not be completed in this environment.
