# AgatuLink

**AI-assisted produce and truck matching for the Agatu–Port Harcourt route.**

AgatuLink is a mobile-friendly competition MVP for exploring how farmers, produce buyers and truck drivers can coordinate yam and rice supply. It demonstrates the proposed marketplace in one browser without requiring a paid API key.

## What the demo can do

- Browse example yam and rice listings, buyer requests and truck capacity.
- Add produce listings, buyer requests, truck profiles and local market price observations.
- List yam by tonnes or pieces and rice by tonnes or mudu, with a price for each selected unit.
- Put different crops in one buyer request, such as 10 pieces of yam plus 5 mudu of rice, with a separate maximum price per item.
- Let buyers open a product detail view to inspect the seller's photo, variety, available quantity, unit price and farm location before adding the listing to a buyer request.
- Let sellers optionally upload a product photo; the browser resizes it and stores it with that local demo listing.
- Compare buyer requests with produce by crop, asking price, available quantity and timing.
- Suggest truck fit using destination, route and capacity.
- Use browser speech recognition to capture a spoken message and create a structured draft.
- View simple comparisons of dated sample prices and calculate recent percentage movement.
- Save changes in the current browser with `localStorage`.

## Important prototype limits

This is a competition demo, not a deployed multi-user marketplace. Listings and uploaded photos are stored only in the browser where they were entered. A farmer using another phone will not see them. There is no sign-in, shared database, messaging, payment, shipment tracking or live market-price feed. Do not enter real phone numbers, private data or live commercial offers.

The speech button uses the browser's Web Speech recognition when available and requests Nigerian English (`en-NG`). Idoma and Tiv voice recognition and translation are not represented as working features in this build; they need speaker-led evaluation and language data before being offered to real users. Matching in the demo uses transparent crop, unit, price, volume, route and date rules. It does not guarantee a sale, transport booking, price or profit. Truck profiles use tonnes, so orders in pieces or mudu need a locally checked estimated total weight before they can be matched to truck capacity. The app does not assume a standard weight for one yam or one mudu.

Sample listings and prices are fictional and for demonstration only.

## Run locally

1. Download or clone this repository.
2. Open `index.html` in a recent browser. Chrome is recommended for the speech-recognition demo.
3. Add a listing, request or truck, then use the matching actions. Data remains in that browser.
4. Select **Reset demo data** in the left navigation to restore the sample content.

No build step or package installation is required.

## Publish on GitHub Pages

1. Create a **public** GitHub repository for the project.
2. Upload the contents of this folder to the repository root: `index.html`, `styles.css`, `app.js`, `.nojekyll`, `README.md` and `.github/workflows/pages.yml`.
3. In the repository, open **Settings → Pages** and set **Build and deployment → Source** to **GitHub Actions**.
4. Open the **Actions** tab. The workflow deploys the site after a push to the `main` branch. When it finishes, GitHub displays the Pages URL in the workflow run and Pages settings.

The workflow is based on GitHub's documented Pages deployment flow. See [GitHub Pages custom workflow documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Path to a real multi-user pilot

A production pilot needs a shared database, user identity and access controls, secure contact sharing, abuse reporting, data backups, and validated Idoma/Tiv speech or translation. Those services require a backend and configuration separate from GitHub Pages. Price comparisons should use dated, verified observations from the markets served, keep units separate, and show transport costs before offering net-proceeds guidance.

## Project scope

Initial route: Agatu, Benue State → Port Harcourt, Rivers State  
Initial produce: yam and rice  
Primary users: farmers, produce buyers and truck drivers
