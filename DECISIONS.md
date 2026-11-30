# Design decisions

## Where the catalogue rules live

One Express API owns featured selection, category ranking, search and enquiry submission. This gives each client the same answers and keeps Fake Store response details behind a TypeScript interface. React and Vite suit the five interactive pages without requiring a separate server to render HTML. npm workspaces keep installation and checks consistent across both apps.

Featured IDs represent the owner's selection and preserve their configured order. An incomplete, duplicate, malformed or unavailable selection falls back to the highest ratings and emits a warning. In a category, the first three ranked products appear once in the top section. Rating ties use review count descending, then ID ascending. Search uses a case-insensitive substring of title, description or category. These choices work for the small upstream catalogue. [Assumptions and contract](SPEC.md)

## Boundaries and tradeoffs

- **Product source.** Services depend on `ProductRepository`. To use a CMS, implement that interface and wire it in `server.ts`. The Fake Store adapter validates responses, caches them in memory and retries transient network and server failures. The cache can serve stale data until its TTL expires.
- **Email.** The API resolves product details itself, escapes customer text for HTML and waits for the sender before confirming receipt. Nodemailer delivers to Mailpit locally. A delivery failure becomes an API error. Enquiries have no durable application record, so a future production version should persist the lead and queue delivery with retries.
- **Abuse controls.** A honeypot suppresses automated submissions and the enquiry route limits requests per IP. nginx supplies the address it observed. Compose binds published ports to loopback. The rate counter and catalogue cache belong to a single API process. Multiple replicas would need a shared limiter and a review of which proxies can reach the API.
- **Presentation.** Shared components and CSS tokens support redesigns. Some layout values remain in global CSS. Product photos use upstream URLs with a local fallback when an image fails. The upstream image host returned a 403 during verification, so original photo availability remains an external dependency.
- **Operations.** The production web image serves static assets through nginx and forwards API traffic over the Compose network. The Node and nginx images could run as ECS/Fargate services. Deployment would require private API networking, health checks, a reviewed proxy configuration and a production mail provider. Mailpit provides local inspection.

## Scope and next steps

Configuration replaces an admin screen for this proof of concept. The small catalogue fits in memory, so pagination, a search index and a database would add setup without improving the required journeys. Automated coverage concentrates on services, adapters, HTTP contracts and UI interactions. Browser and SMTP integration were also checked manually. CI, automated browser tests and AWS provisioning remain outside the implementation.

For the next iteration, first persist enquiries and make delivery retryable so a mail outage cannot lose a lead. Then automate the browser-to-inbox journey in CI and verify upstream photo delivery in the deployment environment. Add catalogue administration or indexed search when the catalogue size and editorial workflow require them.
