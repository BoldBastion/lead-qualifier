[Lead Qualifier](https://apify.com/magicfingers/lead-qualifier?fpr=data)

# AI Lead Qualifier & Outreach Generator

Scrapes company websites, qualifies leads using AI (OpenAI or Anthropic), scores buying intent, identifies pain points, and generates personalized outreach messages.

## What it does

1. **Scrapes** each company website (homepage, about, pricing, team, blog, careers)
2. **Extracts** company name, industry, size signals, tech stack, products/services, recent activity
3. **Qualifies** each lead using your chosen LLM with your product context and ICP
4. **Generates** personalized outreach emails, icebreakers, and buying signal analysis

## Input

| Field | Type | Description |
| --- | --- | --- |
| `companyUrls` | Array | Company website URLs to qualify |
| `yourProductDescription` | String | What you sell (used for AI qualification context) |
| `idealCustomerProfile` | String | Your ICP description |
| `llmProvider` | String | `openai` or `anthropic` |
| `llmApiKey` | String | Your LLM API key (optional — scrape-only mode without it) |
| `llmModel` | String | Model name (default: `gpt-4o-mini`) |
| `maxPagesPerCompany` | Number | Max pages to scrape per company (default: 5) |
| `generateOutreach` | Boolean | Generate outreach messages (default: true) |
| `outreachTone` | String | `Professional`, `Casual`, or `Consultative` |
| `proxyConfiguration` | Object | Proxy settings |

## Output

Each lead produces a JSON object with:

- `companyUrl` — the input URL
- `companyName` — detected company name
- `industry` — classified industry (e.g., "B2B SaaS", "FinTech")
- `estimatedSize` — employee count estimate
- `mainProducts` — list of detected products/services
- `techStack` — detected technologies (React, AWS, Stripe, etc.)
- `recentActivity` — blog posts, hiring activity, pricing changes
- `qualificationScore` — 0-100 AI score
- `qualificationReason` — why the score was given
- `buyingSignals` — detected buying intent signals
- `painPoints` — likely pain points
- `decisionMakerLikely` — who to contact
- `personalizedOutreach` — `{ subject, body }` email
- `icebreaker` — one-liner for cold outreach
- `competitorsMentioned` — competitors found on their site

## Scrape-only mode

If no LLM API key is provided, the actor still scrapes all company data and returns structured results — just without AI qualification scores or outreach messages.

## Pricing

$10.00 per 1,000 leads qualified ($0.01 per lead).

## Tech stack detection

Detects 60+ technologies across categories:

- Frontend: React, Vue, Angular, Svelte, Next.js, Nuxt, Gatsby, Tailwind, Bootstrap
- CMS: WordPress, Shopify, Webflow, Wix, Squarespace, HubSpot
- Cloud: AWS, Google Cloud, Azure, Vercel, Netlify, Cloudflare
- Payments: Stripe, PayPal
- Analytics: Google Analytics, Mixpanel, Amplitude, Segment, Hotjar, PostHog
- Chat: Intercom, Zendesk, Drift, Crisp, Freshworks
- Error tracking: Sentry, Datadog, Bugsnag, LogRocket
- Marketing: Mailchimp, Klaviyo, Marketo, Pardot, Salesforce
- Auth: Auth0, Okta, Firebase, Supabase