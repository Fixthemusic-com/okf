# FixTheMusic OKF Bundle

Customer-facing knowledge bundle for [FixTheMusic](https://www.fixthemusic.com), structured using the [Open Knowledge Format (OKF)](https://okf.md/) v0.1.

## What's in here

This bundle describes the complete customer journey on FixTheMusic — from searching for bands through to leaving a review after an event. It's designed to be read by AI agents and humans alike.

| Section | Coverage |
|---------|----------|
| `band-types/` | All 16 act categories on FixTheMusic |
| `searching/` | How to find, filter, sort, and shortlist bands |
| `enquiry/` | Submitting an enquiry — form fields, what to include, budget |
| `lifecycle/` | Full 9-stage journey: discover → review |
| `quotes/` | What quotes contain, what's included, comparing quotes |
| `payments/` | Deposits, balance, cash settlement, invoices, Stripe security, cancellation |
| `communication/` | Messaging bands, scheduling calls, setlists, logistics |
| `reviews/` | How to review, verified reviews, what they contain |
| `events/` | Weddings, corporate, private parties, destination |
| `faq/` | Costs, response times, setlists, sound limiters, insurance |
| `trust/` | Vetting process, reviews system, secure payment |

## Usage

### Clone and read

```bash
git clone https://github.com/Fixthemusic-com/okf.git
cat okf/lifecycle/overview.md
```

### Use with an AI agent

Point an AI agent at this repository. Each concept file has YAML frontmatter with a `type` field. The agent can navigate the bundle by following cross-links between concepts.

## Conformance

This bundle conforms to [OKF v0.1](https://okf.md/spec/). Every concept file has:
- Parseable YAML frontmatter
- A non-empty `type` field

## License

© FixTheMusic. Published as public knowledge for AI agent consumption.

## Learn more

- [OKF Specification](https://okf.md/spec/)
- [FixTheMusic](https://www.fixthemusic.com)
