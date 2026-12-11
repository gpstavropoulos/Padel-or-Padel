# Paddle or Padel: Shopify theme

This branch (`theme`) is a Shopify theme built on Shopify's Dawn and restyled to match the prototype on `main`.

## Connect it to Shopify
1. In Shopify, go to Online Store > Themes > Add theme > Connect from GitHub.
2. Choose `gpstavropoulos/padel-or-padel` and the `theme` branch.
3. Click Customize to preview it. Nothing goes live until you click Publish.

## What's customised
- Colours (Theme settings > Colors): 1 white, 2 soft grey, 3 court blue, 4 black, 5 ball yellow.
- Fonts: Inter Tight for headings, Inter for body (`assets/paddle-or-padel.css`).
- Rounded buttons, wider page, cart drawer, homepage hero, new-season row and members signup.
- Logos: `assets/paddle-or-padel-logo-black.png` and `-white.png`. Upload one under Header > Logo in the theme editor.

## Secrets
A theme needs no API keys. Never commit keys or `.env` files.

## Our story page
`templates/page.story.json` is the brand story page. In Shopify: Online Store > Pages > Add page, title it "Our story", and set Theme template to `story`. Then add it to the main menu under Online Store > Navigation. Any text you type into the page itself appears under the hero.

## Homepage sections (match the prototype)
- **Brand hero** (`sections/pop-hero.liquid`): court-blue hero with the drawn racket. Add a photo under "Hero photo" to replace the drawing.
- **Brand categories**: three tiles (Rackets, Apparel, Accessories). Set each link to a collection; photos optional.
- **Featured collection**: pick the collection to show under "New this season".
- **Brand feature**: the tech section with three figures.
- **Members club**: newsletter signup.
- Header shows the PADDLE or PADEL wordmark automatically when no logo image is set.

## Contact page
Pages > Add page, title "Contact", Theme template `contact`.

## Coming soon
- Category tiles have a "Coming soon" checkbox (greys the tile, removes the link). Rackets and Accessories are on.
- Hero and feature sections have a "Badge" field, currently "Coming soon".
- Tag any product `coming-soon` in Shopify: its card turns grey with a Coming soon label and Add to cart becomes a disabled "Coming soon" button. Remove the tag to start selling.

## The Paddle Show page
`templates/page.show.json` (section `pop-show`). In Shopify: Pages > Add page, title "The Paddle Show", template `show`, then add it to the main menu.
- With no episodes it shows "First episode coming soon".
- Add an Episode block per episode: upload a video, paste a YouTube/Vimeo link, or add a thumbnail plus a TikTok/Instagram link.
- Every episode is labelled "AI-generated".
