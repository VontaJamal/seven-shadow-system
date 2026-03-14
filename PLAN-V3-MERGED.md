# Seven Shadows Doctrine V3 — Merged Plan + Critique + Corrections

> This file merges the original Codex plan, Faye's deep critique, and Indra's corrections into ONE source of truth for the next Codex pass.

---

## ⚠️ CRITICAL CORRECTIONS FROM INDRA

### Access Shadow = ACCESSIBILITY (not code clarity)
The Access shadow is about **web accessibility** — screen readers, ARIA labels, keyboard navigation, color contrast, alt text, focus management. Making sure every user regardless of disability can use the product equally.

**Codex got this WRONG in the original plan.** "Require structured, plain-language review output for AI-assisted reviews" is NOT what Access means. Fix this everywhere. The Access shadow's doctrine is: "Every user deserves the full experience. If someone can't use what you built because you didn't consider how they navigate the world, you didn't finish building it."

### File Paths = Windows First
All paths in the original plan use `./`. We are **Windows-first** now. The correct base path is `D:\Code Repos\seven-shadow-system\`. Update all references.

---

## PHASE ORDER (REVERSED FROM ORIGINAL)

The original plan builds plumbing first (schemas, migrations, engines) and treats the doctrine narrative as a line item. **This is backwards.**

### Correct build order:
1. **Phase 1: The Doctrine** — Write the actual philosophy for all 7 shadows
2. **Phase 2: The CLI Experience** — What developers SEE when they run commands
3. **Phase 3: The Policy Engine** — Per-shadow evaluators and enforcement
4. **Phase 4: The Integration** — CI workflows, PR templates, branch protection

**Ship the soul first. Ship the plumbing second.**

---

## THE SEVEN SHADOWS — Corrected Definitions

Each shadow needs: a NAME, a PHILOSOPHY (real belief system, quotable), KEY PRINCIPLES (3-5 rules flowing from the belief), and ANTI-PATTERNS (what violating this shadow looks like).

### 1. Security

**The Belief (from Indra):**
"Our software needs to be an impenetrable fortress. No cross-site scripting, no SQL injection, no network tracking, no open passwords. Bank-grade, vault-like security. Impenetrable from anybody's pen test. Any cracks found are immediately patched, flagged, reported on, and given coverage of impact to the overall system. This is one of the things most vibe coders get wrong — they just think about building an app that does stuff and don't think about the security of the data they're in control of. Their users' data. We very much care about the privacy and data protection of our users and ourselves when we use our own products."

**Doctrine distilled:** Security isn't a feature you add later. It's the foundation everything else sits on. Vibe coders ship apps and pray nobody pokes at them. We build fortresses. No exposed secrets in code, no unvalidated inputs, no trusting client-side data, no open doors left for someone to walk through. When a crack IS found — and eventually one will be — it gets patched immediately, the impact gets assessed across the entire system, and it gets documented so it never happens again. You are responsible for every piece of data your users trust you with. Act like it.

**Enforcement:**
- Block on: hardcoded secrets/tokens/API keys, SQL injection vectors, XSS vulnerabilities, missing input validation on user-facing endpoints, unencrypted sensitive data, missing auth on protected routes
- Warn on: dependencies with known CVEs, missing CSRF protection, overly permissive CORS, security headers not set, AI-generated code with unverified trust boundaries
- Goal: every PR is pen-tested in principle before it merges — nothing ships that you wouldn't trust with your own data

### 2. Access — ACCESSIBILITY

**The Belief (from Indra):**
"I have ADHD. My brother has autism. My aunt's got dementia. I know plenty of people with plenty of things that make them a little different, and I want everybody to be able to use my stuff all the same. People always call out bad accessibility in software and how nobody gives enough attention to it, especially when people are just doing things for money. I want all of my stuff to be usable by as many people as possible. That's always been a care for me.

Watching anime made me very accepting — Luffy is friends with fishmen, a reindeer, toy people with human souls. He just rolls with it and that's what I do. I don't care what you are, what you look like. As long as you're cool and we're vibin' then we're cool. I accept people for who they are and don't want them to ever feel bad about who they are."

**Doctrine distilled:** Your software should never make someone feel like they weren't considered. If a person with a screen reader, a keyboard-only setup, ADHD, color blindness, or any other difference can't use what you built the same as everyone else — you didn't finish building it. Accessibility isn't a checklist. It's respect.

**Enforcement:**
- Block on: missing alt text on images, missing ARIA labels on interactive elements, insufficient color contrast ratios, keyboard-inaccessible UI components
- Warn on: missing skip-nav links, missing focus indicators, untested screen reader flows, missing lang attributes
- Goal: nobody gets a lesser experience because of how they navigate the web
- **THIS IS NOT ABOUT CODE CLARITY OR READABLE OUTPUT. IT IS ABOUT WEB ACCESSIBILITY FOR USERS WITH DISABILITIES.**

### 3. Testing

**The Belief (from Indra):**
"Testing is about making sure things don't break and that they behave the way we expect when a real user uses our system. We write mostly integration tests, end-to-end tests, and smoke tests. We use unit tests sparingly and only on critical things. We don't write tests just to write tests — we test actual workflows and behaviors that people would do on the real application. Our tests need to mimic real user behavior using the right testing methods and event simulations. This goes brother and sister with Accessibility because we can test for that too. And this is where Mock Service Worker comes in — using the right tools for the job and not having our tests rely on outside systems."

**Doctrine distilled:** Tests exist to prove your app works the way a real person would use it. Not to hit a coverage number. Not to pad a CI badge. Integration and end-to-end tests that simulate real user workflows are worth more than 100 unit tests on utility functions nobody calls directly. Mock your external dependencies (MSW, not hitting real APIs in tests), test the behaviors people actually perform, and make sure your tests would catch the bug BEFORE the user finds it. Testing and Accessibility are siblings — if you're testing user behavior, you should be testing that ALL users can perform those behaviors. Sparingly doesn't mean never — unit test the critical math, the money logic, the stuff that costs you if it's wrong. But the bulk of your confidence should come from tests that look like a real person clicking through your app.

**Recommended tools:** Mock Service Worker (MSW) for API mocking, Cypress/Playwright for E2E, Testing Library for integration (user-event based, not implementation details).

**Enforcement:**
- Block on: code changes to critical paths with zero test coverage, tests that rely on external APIs without mocking, behavior-changing PRs with no integration or E2E test added
- Warn on: unit-test-only coverage on user-facing features (where's the integration test?), snapshot-only testing with no behavioral assertions, test files that test implementation details instead of user behavior
- Goal: every PR that changes what a user experiences includes a test that proves the experience still works

### 4. Execution

**The Belief (from Indra):**
"Mamba Mentality. Kobe Bryant. We care how we rest at the end, not the middle. How you do anything is how you do everything. We make sure our shit is up to par, up to standard, and we keep track of learning and the world around us to make sure we're executing at the highest level."

**Doctrine distilled:** Execution isn't about shipping fast — it's about shipping RIGHT. Kobe didn't just take shots, he took the RIGHT shots after putting in more work than anyone else. Your CI is red? Fix it before you merge. Discussions unresolved? Settle them before you ship. Standards exist because cutting corners compounds — what you let slide today becomes the bug that takes down production tomorrow. How you do anything is how you do everything. Execute at the highest level or don't ship it yet.

**Enforcement:**
- Block on: unresolved CI failures, open discussion threads with no resolution, merging with known broken tests
- Warn on: bounded operational debt, skipped non-critical checks, stale branches with merge conflicts
- Goal: nothing merges that you wouldn't be proud of at the finish line — not in the middle of the race, at the END

### 5. Scales — SCALABILITY & SYSTEM DESIGN

**The Belief (from Indra):**
"Making sure our systems are designed in the most elite way to scale for their size and complexity. We do not over-engineer — if we need to scale for 100 people, we build it for 100 people. For 1,000, we build for 1,000. But if we need to expand to 10 million, we are prepared. We look ahead and build infrastructure and set up the right paradigms so any system of ours can grow in complexity while being simple enough at the time that it comfortably gets the job done."

**Doctrine distilled:** Build for what you need NOW, but architect so you're never trapped. Over-engineering for scale you don't have is waste. Under-engineering for scale that's coming is negligence. The right answer is always: simple enough to work today, structured enough to grow tomorrow. Your PR shouldn't introduce patterns that paint the system into a corner, and it shouldn't add complexity that nobody asked for yet. Right-size everything. Elite system design isn't building the biggest thing — it's building the thing that can BECOME the biggest thing when it needs to.

**Enforcement:**
- Block on: architecture decisions that create hard scaling ceilings, monolithic changes that should be modular, tightly coupled components that prevent independent scaling
- Warn on: over-engineered abstractions for current scale, missing consideration for growth paths, blast-radius PRs that touch too many systems at once
- Goal: every system can grow in complexity without being rewritten from scratch — but nothing is built bigger than it needs to be right now

### 6. Value — USER-CENTRIC & PRODUCT-CENTRIC THINKING

**The Belief (from Indra):**
"Everything on the page needs to have a purpose and a value. It needs to have an intent — even if that intent is user delight. Nothing should be there just to be there. We want to reduce things so the user has to think about the least amount of things on any individual page to get value out of it. This is thinking in a user-centric and product-centric mindset for all of our decisions. Even if we have no intention of making money from a project, it needs to be built as if we're thinking about the value it provides from both viewpoints. We can prioritize differently and place less urgency on features because we're not getting paid, but we still ask: 'Is this something that actually needs to be there, and what value does this give to the user or enhance the product?'"

**Doctrine distilled:** Every element, every feature, every line of UI exists to serve someone. If it doesn't help the user accomplish something, delight them, or make the product better — it's noise. Cut it. This isn't minimalism for aesthetics — it's discipline. A page with 20 things competing for attention serves nobody. A page where every element earns its place serves everyone. Think user-centric: does this help the person using it? Think product-centric: does this make the product stronger? If the answer to both is no, it doesn't ship. This applies whether you're building for profit or open source — the standard doesn't change just because nobody's paying.

**Enforcement:**
- Block on: UI additions with no clear user intent or product value, features that duplicate existing functionality without improvement, dead code or unused components left in PRs
- Warn on: overly complex UI where simpler achieves the same goal, features added without consideration of how they affect the existing user flow, "nice to have" additions that increase cognitive load without proportional value
- Goal: every PR that touches the user experience should be able to answer "what value does this add?" — and "because I felt like it" isn't an answer

### 7. Aesthetics

**The Belief (from Indra):**
"I care about how shit looks. I'm a good looking guy and I care about how I look, so I'm damn sure gonna care about how my websites look. I don't want them to be boring — I want them to have some flavor. But for most people, I know that's not their main concern. Really what this comes down to is: make sure your stuff is responsive, it goes with the theme of the site, it fits in, and it adheres to any agreed-upon design the team has set."

**Doctrine distilled:** Your UI is the first thing people judge. If it looks broken, unresponsive, or like it doesn't belong on the same page as everything else — it doesn't matter how clean the code is underneath. Aesthetics isn't vanity. It's making sure what you ship LOOKS like it was built by someone who gives a damn. Responsive design, consistent theming, and respecting whatever design system the team agreed on. Don't be boring, but don't break the vibe either.

**Enforcement:**
- Block on: broken responsive layouts, components that visually break the existing design system, style/lint violations on touched surfaces
- Warn on: inconsistent spacing/naming, UI that technically works but clashes with established theme, missing responsive breakpoints
- Goal: everything that ships looks like it belongs — cohesive, intentional, not an afterthought

> **NOTE:** Shadow names (The Watcher, The Gate, etc.) are proposals. Indra has final call. The point: each shadow should feel like a DISCIPLINE with a worldview, not a checkbox category.

---

## WHAT TO CUT FROM V3

These add complexity without adding value at current scale:

- **Anti-gaming clauses** — premature. No users are gaming the system yet. Add when there's data showing abuse patterns.
- **Approver field on exceptions** — over-engineered for indie devs and small teams. The person writing the exception IS the approver. Keep it simple: check + reason + expiry.
- **Hybrid Guard + Sentinel merge** — two evaluation paths merged adds complexity. Pick the stronger path for V3, add hybrid in V4.
- **Migration script (v2 → v3)** — no v2 users need this yet. Add when there's demand.
- **Preview environment scripts** — nice-to-have, not essential for V3.

---

## WHAT TO ADD TO V3

- **Branded enforcement stages** — not "monitor/partial/full." Use lore-aligned terminology that feels like progression (belt system, gate levels, shadow ranks — whatever fits the brand).
- **CLI output styling guide** — colors, formatting, spacing. What does `7s shadow-gate` actually LOOK like? The output IS the brand.
- **Quickstart doctrine** — 1-page version someone can read in 2 minutes and walk away changed.
- **Ecosystem connection** — this is a Sovereign kingdom, not a standalone tool. Reference the broader ecosystem where appropriate.
- **MSW (Mock Service Worker)** — add as a recommended tool under the Testing shadow. Indra specifically wants this included.

---

## IMPLEMENTATION PLAN (kept from original, reordered)

### Phase 1: Doctrine Sources of Truth
- Write narrative doctrine in `references/seven-shadow-doctrine.md` — **THIS IS THE PRODUCT. Not a line item.**
- Each shadow gets full philosophy + principles + anti-patterns
- Define machine doctrine schema + sample config in `schemas/shadow-doctrine-v1.schema.json` and `config/shadow-doctrine.sample.json`
- Add `templates/agent-doctrine.yml` for AI agent contracts

### Phase 2: CLI Experience
- Implement `7s doctrine` — prints the doctrine beautifully in terminal
- Implement `7s shadow-gate` in `src/commands/shadowGate.ts` — styled per-shadow pass/warn/block output
- Implement `7s doctrine-lint` — validates doctrine + policy compatibility
- Add `--policy` (v2/v3), `--doctrine`, `--exceptions`, `--format md|json` flags
- **Design the output FIRST, then build the logic behind it**

### Phase 3: Policy Engine
- Add v3 policy schema in `schemas/policy-v3.schema.json` and sample in `config/seven-shadow-system.policy.v3.sample.json`
- Keep v2 runtime-compatible
- Create per-shadow evaluators in `src/shadows/` with shared review-quality primitives
- Add deterministic finding/remediation code families: `SHADOW_<DOMAIN>_*`
- Simple exception mechanism: `config/shadow-exceptions.sample.json` with check + reason + expiry fields only

### Phase 4: Integration
- Add doctrine validation step to `.github/workflows/ci.yml`
- Update workflow template to run `shadow-gate`
- Update `.github/pull_request_template.md` for per-shadow evidence fields
- Update `docs/branch-protection.md` required checks list
- Update README, `docs/policy-governance.md`, and changelog

### Phase 5: Testing
- v3 policy schema validation tests
- One pass/warn/block fixture set per shadow
- Graduated rollout stage tests (branded stage names)
- Exception mechanism tests (valid, expired, missing fields)
- Integration test for `shadow-gate` command
- Conformance fixtures and report snapshots

---

## BRANCH AND MERGE DISCIPLINE
- Create branch `cx/seven-shadows-doctrine-v3`
- Keep `main` untouched until PR is ready
- Never mark done unless tree is clean
- Open PR with migration notes and rollout stage defaults
- Ensure all CI checks pass before merge
- Delete branch after merge

---

## ASSUMPTIONS
- Policy v2 remains supported; v3 is new default for doctrine-grade enforcement
- New repos start at lowest enforcement stage (branded name TBD)
- Small/medium/large PR shadow coverage defaults: 1/2/3 domains
- GitHub-first using current Sentinel capabilities; non-GitHub remains deterministic not-implemented
- Local overrides are constrained and auditable
- Exceptions are temporary, explicit, and always reported in output
