<img src="./assets/profile-header.svg" alt="eraffiniert · Engineering intelligence. AI agents, incident response and reliable systems." width="100%">

**I build AI systems for operational problems where a plausible answer isn't enough.** My focus is incident response: turning scattered signals into an evidence trail people can inspect before they act.

[Current build](#current-build) · [Engineering principles](#engineering-principles) · [My posts on X ↗](https://x.com/eraffiniert)

## Current build

### ◈ Incident Intelligence

An early-stage portfolio project exploring how AI can help investigate an IT incident without taking control of the response. The first milestone uses a synthetic incident: build a timeline, weigh competing explanations, and propose a next step a responder can review.

`Status: design phase` · `Synthetic data only`

<img src="./assets/incident-reasoning.svg" alt="1. Observe: read signals and build a timeline. 2. Verify: link evidence and check competing causes. 3. Decide: propose a next step and leave the decision to a human." width="100%">

<details>
<summary><strong>▸ Walk through a fictional incident</strong></summary>

**Signal:** Checkout errors rise shortly after a release. The timing makes the release a reasonable suspect, but it doesn't establish the cause.

**Cross-check:** In this example, the old and new versions fail at similar rates, while payment-provider timeouts rise across both. That weakens the release hypothesis and makes the upstream dependency worth investigating first.

**Next step:** Ask the payments owner to check the provider's error breakdown. Show what supports the recommendation, what contradicts it, and what remains unknown. Don't trigger a rollback on the basis of timing alone.

</details>

## Engineering principles

- **◎ Keep claims traceable.** Make it easy to see which observations support a claim and which ones don't.
- **◇ Limit what agents can do.** Give them the tools they need to investigate. Keep consequential decisions with people.
- **△ Test the awkward cases.** Use repeatable scenarios with missing data, contradictory evidence, and tool failures.

<details>
<summary><strong>▸ Tools and techniques</strong></summary>

- **Application development:** Python, TypeScript, React
- **AI integration:** OpenAI API, function calling, MCP
- **Testing and delivery:** pytest, Docker, GitHub Actions

</details>

---

[**@eraffiniert on X ↗**](https://x.com/eraffiniert)
