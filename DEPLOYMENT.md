# TechShelf 1.0 Website

This is a static website built with HTML, CSS, and vanilla JavaScript. It is independent of the mobile app and has no backend dependency.

## Preview locally

From this website directory, run:

```powershell
python -m http.server 4173
```

Then open <http://localhost:4173/>. The privacy policy and terms are at `/privacy` and `/terms`. Stop the local preview with Ctrl+C. Python's built-in server is for preview only, not production hosting.

## Current Vercel deployment

The site is deployed on Vercel at <https://techshelf1.vercel.app/>. The public legal-page URLs are:

- <https://techshelf1.vercel.app/privacy>
- <https://techshelf1.vercel.app/terms>

The site is static, so no build command or environment variables are required. To publish changes from this directory with Vercel CLI:

1. Install the Vercel CLI with `npm install --global vercel` if it is not already installed.
2. Run `vercel login` and authenticate to the account that owns the TechShelf project.
3. Run `vercel link` and select the existing TechShelf Vercel project. Check that the linked project is the one with `techshelf1.vercel.app` attached.
4. Run `vercel --prod` to build and publish the current directory.
5. Confirm the deployment is Ready in the Vercel dashboard, then open `/`, `/privacy`, and `/terms` directly.

Do not upload `.vercel`, local environment files, credentials, or unrelated mobile-app files. The website does not need secrets or a backend service.

## Connect a custom domain later

1. Purchase a domain from a registrar when ready.
2. In Vercel project settings, add the domain (and a `www` variant if desired), then follow Vercel's DNS instructions at the registrar.
3. Wait for DNS propagation and for Vercel to provision HTTPS. Test both hostnames and choose one canonical hostname, redirecting the other to it.
4. Use the final public HTTPS URLs wherever the site is listed. Do not enter localhost or invented URLs in public settings.

## Google Search Console domain verification

1. After purchasing and connecting a domain, add its root domain as a **Domain property** in Google Search Console. Domain properties require DNS verification. Search Console will provide a unique TXT record; add that exact record at the registrar and use Search Console's Verify action after DNS updates propagate. Keep the record in place to maintain verification.
2. Use Google's [Domain property setup](https://support.google.com/webmasters/answer/34592) and [DNS ownership verification steps](https://support.google.com/webmasters/answer/9008080) for current instructions.
3. Google OAuth branding review requires ownership verification for domains used by homepage, privacy, terms, and OAuth origins or redirect URLs. A provider-hosted `vercel.app` subdomain may not be a domain you can verify; confirm Google's current requirements before relying on it for OAuth branding.

## Before publication

- Confirm the operator name and `Satoworks45@gmail.com` as the public contact.
- Review the privacy policy against Vercel's actual hosting and request-log practices.
- Confirm the intended website audience, governing jurisdiction, and any required local consumer terms.
- The Privacy Policy and Terms in this folder cover the public website only. Prepare separate mobile-app legal documents before publishing app-store or other app-specific policy links.
