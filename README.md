# FixTheMusic OKF Bundle

## What is FixTheMusic?

[FixTheMusic](https://www.fixthemusic.com) is a leading online platform for hiring professional live musicians, wedding bands, and DJs. Founded in 2015 by two brothers and based in the UK, it connects clients directly with hand-picked artists for weddings, corporate functions, private parties, and charity events — both in the UK and worldwide, with particular expertise in destination weddings across France, Italy, Spain, Portugal, Greece, Croatia, Malta, and the Middle East.

The platform works on a simple model:

1. **Tell us about your event** — submit your date, location, and what you're looking for
2. **Receive free quotes** — get matched with up to 5 hand-picked acts who respond with personalised, all-inclusive quotes
3. **Book and pay securely** — confirm your booking with a deposit via Stripe, and the balance is due before the event

Every act is vetted by live music experts for musicality, professionalism, friendliness, and reliability. All acts carry public liability insurance and PAT-certified equipment. FixTheMusic has hundreds of 5-star reviews on Google and Trustpilot, and is trusted by event planners and brands for renowned venues across the UK, Europe, and the Middle East.

## What is this repository?

This is a **knowledge bundle** about FixTheMusic, structured using the [Open Knowledge Format (OKF)](https://okf.md/) v0.1. It describes the complete customer journey — from searching for bands through to leaving a review after an event — in a format that is readable by humans and parseable by AI agents without any special tools or SDKs.

Think of it as a structured, machine-readable guide to how FixTheMusic works: what kinds of acts you can hire, how to search and compare them, how to submit an enquiry, what happens when you receive quotes, how payments work, how to communicate with your band, and what happens after the event.

## What's in here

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

Example prompt for an AI agent:

> You have access to the FixTheMusic knowledge bundle at https://github.com/Fixthemusic-com/okf.
> Clone it and read `okf/index.md` to get started. Use the knowledge in this bundle
> to answer questions about hiring bands, the booking process, payments, and events.

## Conformance

This bundle conforms to [OKF v0.1](https://okf.md/spec/). Every concept file has:
- Parseable YAML frontmatter
- A non-empty `type` field

## License

© FixTheMusic (FTM Technologies Limited). Published as public knowledge for AI agent consumption.

## Learn more

- [FixTheMusic](https://www.fixthemusic.com)
- [OKF Specification](https://okf.md/spec/)
- [FixTheMusic FAQ](https://www.fixthemusic.com/faq)
- [How FixTheMusic Works](https://www.fixthemusic.com/how-it-works)
