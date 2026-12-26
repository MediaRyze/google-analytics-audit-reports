# Google Analytics Audit & Reports

Six skills for website owners, shops and marketers who use Google Analytics 4. Your AI assistant checks if the numbers can be trusted, shows where visits and enquiries come from, finds pages that bring few results and writes the monthly report in plain words. Each answer names its dates and what was not checked.

This plugin is independent of Google, OpenAI, Microsoft and Perplexity. They do not make, sponsor or endorse it.

"Reports" means that the skills read your numbers and write down what they show. They do not change settings, tags or pages by themselves.

## How to start

1. Install the plugin.
2. Give your AI assistant the numbers. There are two ways:
   - **From files:** open a report in Google Analytics, use the share button and export it as CSV. The Traffic acquisition report is enough for a first answer. You can also paste rows from a table.
   - **Live:** set up an MCP connector for Google Analytics in your AI app. The assistant can then read the reports itself.
3. Ask a question from the list below. If something is missing, the assistant names the report it needs.

Not sure where to begin? Start with the setup audit. If the counting is wrong, the other reports are wrong too.

## What you can ask

- "Is my Google Analytics set up correctly?"
- "Which channel brings us the most enquiries, and what changed since last month?"
- "Which landing page should I fix first?"
- "How many visitors come from ChatGPT and Perplexity?"
- "Is my contact form counted once, or twice?"
- "Write the monthly website report for my boss."

## Skills

| Skill | Ask for | Result |
|---|---|---|
| `ga4-setup-audit` | "Audit my GA4" | A verdict for each number and a repair list in order |
| `ga4-channel-report` | "Where does my traffic come from" | Channels compared with a fair period, and campaign tags to correct |
| `ga4-landing-pages` | "Which pages do not convert" | Entry pages with the size of the gap and the first change |
| `ga4-ai-traffic` | "Show me AI traffic" | Visits, pages and results from AI assistants, and what cannot be seen |
| `ga4-key-event-check` | "Is my form tracked" | A test plan, a verdict and a note for the web developer |
| `ga4-monthly-report` | "Write the monthly report" | One page: what changed, likely reasons, what to do |

## What data each skill uses

| Data | Skills |
|---|---|
| Traffic acquisition report | `ga4-setup-audit`, `ga4-channel-report`, `ga4-ai-traffic`, `ga4-monthly-report` |
| Landing page report | `ga4-setup-audit`, `ga4-landing-pages`, `ga4-ai-traffic`, `ga4-monthly-report` |
| Events report | `ga4-setup-audit`, `ga4-key-event-check` |
| Settings or screenshots from Admin | `ga4-setup-audit`, `ga4-key-event-check` |
| Generative AI report from a linked Search Console (optional) | `ga4-ai-traffic` |
| Your real number of orders or enquiries | `ga4-setup-audit`, `ga4-key-event-check` |

Viewing rights for the property are enough for exports.

## Stay in control

The plugin consists of text instructions. It has no connector, no script and no hook. The connector you choose decides what the assistant can read.

- All six skills only read your Google Analytics property.
- `ga4-monthly-report` can save or send a finished report if you ask for it and your tools allow it. You see the text and the recipients first, and nothing happens without your yes.
- `ga4-key-event-check` asks you to send a test form or place a test order. You do this yourself. The test leaves a real entry, so tell your team before you start.

These are instructions and not a technical lock. If you want to be sure, give the connector read access only.

Limits in the skills, for example how many visits are enough for a verdict, are rules of thumb.

## If something does not work

- **No data:** check that the connector is signed in and can see the right property.
- **The last days look low:** Google needs up to two days to process data. The skills leave these days out.
- **Numbers differ from your shop or from Google Ads:** some visitors refuse tracking, and Google Ads counts by other rules. Ask for the setup audit if the gap is large.
- **A menu item is not where the skill says:** Google moves settings from time to time. Use the search in Admin.
- **The answer says "too little data":** use a longer period.

## Privacy and support

The plugin does not collect or keep any data. Read [PRIVACY.md](PRIVACY.md) for details. Leave out names, email addresses and phone numbers of customers when you share files. Questions and problems go to the Issues tab of this repository.

## License

MIT. See the LICENSE file.
