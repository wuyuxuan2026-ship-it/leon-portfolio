# Leon’s developer portfolio

[Open the live portfolio](https://leon-portfolio.leon-piggyway-lab.workers.dev/)

A responsive portfolio built in HTML and CSS from the [desktop and phone designs in Figma](https://www.figma.com/design/93kiQe6JPmeJoKAtdtwdxP). The three project cards open their source repositories. The site serves Inter locally under the SIL Open Font License in `public/FONT-LICENSE`.

## Run locally

Install Node.js 24 and run `npx wrangler@4.121.0 dev` from the repository root. Open the local URL Wrangler prints. The site uses static assets in `public/` and requires no build step.

## Deploy

Push to `main`. GitHub Actions deploys the contents of `public/` with Wrangler using the repository secrets `CLOUDFLARE_ACCOUNT_ID` and `CLOUDFLARE_API_TOKEN`. For a manual deployment, authenticate with `npx wrangler@4.121.0 login`, then run `npx wrangler@4.121.0 deploy`.
