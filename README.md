<img src="./assets/profile-header.svg" alt="eraffiniert. Engineering intelligence: AI agents, incident response and reliable systems." width="100%">

**I build AI systems for operational problems where a plausible answer isn't enough.** During an incident, alerts, deployment notes, and updates from responders rarely tell the same story. I'm interested in systems that turn those fragments into a timeline, surface conflicting evidence, and help a responder decide what to check next.

[🛠️ Current build](#current-build) | [🧭 Engineering principles](#engineering-principles) | [💬 Posts on X](https://x.com/eraffiniert)

## Current build

### 🔎 Incident Intelligence

**Status: design phase.** I'm designing the first milestone around one synthetic checkout incident. The goal is to take a small set of alerts, logs, and deployment events and produce something a responder can review: a timeline, a comparison of likely causes, and a suggested next step. Each finding should point back to the observation it came from. The project is designed to support triage; it won't make changes to production systems.

<img src="./assets/incident-reasoning.svg" alt="1. Observe: read signals and build a timeline. 2. Verify: link evidence and check competing causes. 3. Decide: propose a next step and leave the decision to a human." width="100%">

<details>
<summary><strong>🧪 Walk through a fictional incident</strong></summary>

| Time (UTC) | What the responder sees |
| --- | --- |
| 14:02 | A new checkout version rolls out to a subset of traffic. |
| 14:06 | Checkout failures rise. The release is the obvious first suspect. |
| 14:09 | Old and new versions show similar failure rates. Calls to the payment provider are timing out on both. |

**What I'd investigate first:** The timing supports checking the release, but the version-by-version comparison weakens the case for a bug isolated to the new version. I'd ask the payments owner to check whether the timeouts begin in our client, at the network boundary, or at the provider. The signals in the timeline don't distinguish those yet.

**What would change my mind:** If the new version fails more often once we compare equivalent traffic, I'd move the release back up the list. Until then, the assistant should record the uncertainty and leave any rollback decision to the incident lead.

</details>

## Engineering principles

- **🔍 Make claims traceable.** A responder should be able to open the observation behind a claim, see its timestamp, and tell where the evidence ends and the interpretation begins.
- **🔒 Keep tool access narrow.** Reading a timeline and recommending a check are different from restarting a service. Start with read-only tools and make it explicit who owns the next decision.
- **🧪 Test the awkward cases.** A useful test includes a missing log, a misleading alert, or contradictory timestamps. I want to see whether the system lowers its confidence and asks for the missing evidence rather than filling the gap.

<details>
<summary><strong>🧰 Tools and techniques</strong></summary>

- **Application development:** Python, TypeScript, and React for backend logic and interfaces that make evidence and timelines easy to inspect.
- **AI integration:** OpenAI API, function calling, and MCP to connect models to narrowly scoped tools and structured results.
- **AI-assisted coding:** Grok Build / Cursor, OpenAI Codex, Gemini Antigravity.
- **Testing and delivery:** pytest for repeatable checks, Docker for consistent local environments, and GitHub Actions for CI.

</details>

---

[💬 **@eraffiniert on X**](https://x.com/eraffiniert)
