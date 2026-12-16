# Decisions

The ledger for this product. Newest first. Every thread reads it before working and adds to it through its pull request.

An entry is written when something was chosen over something else: a direction, a layout, a stack, a cut. It records what was looked at, not only what won, so nobody rebuilds a rejected option later.

Rules:

- Add entries. Do not rewrite old ones. To reverse a decision, write a new entry that names the one it replaces.
- "Rejected" keeps the user's own words where there are any.
- A number is measured or it is left out.
- Before proposing options for anything, search this file for the same question.

## Format

```
## YYYY-MM-DD: <the decision, as a sentence>

Area: <brand | layout | interaction | content | architecture | data | scope | release>
Compared: <what was built or laid out side by side, and where: canvas link, `?v=` switch, spike branch>
Chosen: <which, and the reason>
Rejected: <each other option, and why it lost>
Evidence: <screenshots, a measurement, a test result, with paths under evidence/>
Follow-up: <what this commits us to, or what to check later. Omit if none.>
```

## Taste notes

What the user likes and dislikes for this product, in their words. These belong to this product only. Add a line when a pick or a rejection says something general about how this product should look or feel.

Likes:

- <e.g. "light, open pages with the headline on the page">

Dislikes:

- <e.g. "heavy dark blocks across the top of every screen">

---

<entries start here, newest first>

## 2026-12-16: This repo holds a draft bet only, to test the Discovery Kit's handoff

Area: scope
Compared: building Narrated hands now; handing it off as a draft brief only; keeping it as a signal in the Discovery Kit
Chosen: a draft brief only, Bob on a decision card in the Discovery Kit project, 2026-12-16. Bob: "we're just doing this for testing the discovery kit right? I dont want to muddy this project space up with a completely different product".
Rejected: building it now, because Bob's interest was "kind of cool", not a decision to build. Keeping it as a signal, because the handoff had never been tried.
Evidence: FLX-2/discovery-kit `evidence/measurements/2026-12-16-taste-test-2/`
Follow-up: Bob accepts or kills `BRIEF.md` here. If he ever builds it, it gets its own project, not the Discovery Kit's.
