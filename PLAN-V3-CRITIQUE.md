# Seven Shadows Doctrine V3 — Deep Critique & Upgrade

## What the Original Plan Gets RIGHT
- Per-shadow block/warn/pass structure is the correct architecture
- Graduated rollout (monitor → partial → full) prevents day-one rage quits
- Exception mechanism with expiry prevents permanent "just disable it"
- Machine-readable + human-readable doctrine is the right duality
- Test cases are thorough for the mechanical side

---

## CRITIQUE — What's Wrong

### 1. The Shadows Have No Soul

The seven shadows are named: Security, Access, Testing, Execution, Scales, Value, Aesthetics.

That reads like an ISO compliance checklist, not a doctrine. Where is the PHILOSOPHY? Someone installs `7s`, reads the doctrine, and gets: "Access: Require structured, plain-language review output for AI-assisted reviews."

That's a rule. Not a doctrine. Nobody tattoos a rule on their arm.

**CRITICAL CORRECTION:** The Access shadow is about ACCESSIBILITY — screen readers, ARIA labels, keyboard navigation, color contrast, alt text. Making sure every user regardless of disability can use the product equally. Codex interpreted it as "code clarity / readable output" which is WRONG. Fix this everywhere.

A DOCTRINE sounds like: "Every user deserves the full experience. If someone can't use what you built because you didn't consider how they navigate the world, you didn't finish building it."

Every shadow needs a belief system FIRST, then the enforcement rules flow FROM that belief. Right now the plan skips straight to enforcement with no soul underneath.

### 2. It's Trapped in PR Review

The entire plan assumes Seven Shadows = PR gating tool. Every shadow is defined by what it blocks/warns on in a pull request.

But a DOCTRINE should be bigger than that. The Testing shadow shouldn't just be "block when test evidence is absent." It should be a philosophy about quality that applies to:
- How you write code
- How you review code
- How you architect systems
- How you think about risk

The PR gating is ONE EXPRESSION of the doctrine. The doctrine itself is the worldview. If someone reads the Testing shadow's doctrine and walks away with a new way of thinking about quality — even if they never use the CLI — we won.

### 3. Way Too Many Files for V3

The plan creates:
- 3 new JSON schemas
- 2 new sample configs
- 1 migration script
- 1 narrative doctrine
- 1 agent doctrine YAML
- 1 exception schema + sample
- New CI workflows
- Updated PR templates
- Preview scripts

That's ~15 new files. For a tool most people haven't installed yet.

**The doctrine content is the product.** Ship that first. The schemas and migration tools are infrastructure for a scale that doesn't exist yet. Build the thing people actually read and care about, THEN add the enforcement engine.

### 4. No Actual Doctrine Written

This is the biggest problem. The plan describes the STRUCTURE of a doctrine but never writes the DOCTRINE. It's an architecture document for a building with no blueprints for the rooms.

"Write narrative doctrine in /references/seven-shadow-doctrine.md" is a line item, not a deliverable. That file IS the product. Everything else is plumbing.

### 5. The Exception Mechanism is Over-Engineered

Required fields: check code, scope (PR/repo), reason, approver, expiry.

For an open source CLI? This is enterprise RBAC energy. The audience is individual developers and small teams. A `.shadow-exceptions.json` with `{ "check": "...", "reason": "...", "expires": "..." }` is enough. Skip the approver field — in a small team, the person writing the exception IS the approver.

Add approver/scope when there's demand. Don't build for Fortune 500 governance when your users are indie devs.

### 6. "Anti-Gaming Clauses" Are Premature

Nobody is gaming your system. You don't have enough users for abuse patterns to emerge. This is solving a problem that doesn't exist yet and adding complexity to prevent theoretical bad actors.

Ship value. If gaming becomes real, you'll see the patterns and can address them with data. Don't pre-optimize for bad faith.

### 7. The Developer Experience Is Invisible

The plan never describes what a developer SEES. What does `7s shadow-gate` output look like? Is it a wall of JSON? A beautiful CLI report? A color-coded pass/fail? The plan is all internals and zero UX.

The CLI output IS the brand. If someone runs `7s shadow-gate` and gets ugly JSON, the doctrine doesn't matter. If they get a clean, sharp, styled report that tells them exactly what to fix and WHY — that's the moment they become a fan.

### 8. Hybrid Guard + Sentinel Adds Unnecessary Complexity

Merging two evaluation paths in V3 is scope creep. Pick the stronger path, make it excellent. Add the hybrid merge in V4 when both paths are proven independently.

### 9. The Brand Language is Missing

"monitor → partial → full" is fine mechanically but completely ignores the existing brand. The Seven Shadow System has a lore. Where's the belt system? Where's the gate metaphor? A user should feel like they're LEVELING UP their repo, not configuring compliance stages.

Call them something that fits: `Apprentice → Warrior → Master` or `Genin → Chunin → Jonin` or use the existing shadow gate terminology. The enforcement stages should FEEL like progression.

### 10. Mac Paths Throughout

Every file path is `./...`. We're Windows-first now. Codex needs to know the actual paths are `D:\Code Repos\seven-shadow-system\`.

---

## UPGRADE — The V3 That Should Ship

### Priority Order (REVERSED from original plan)

**Phase 1: The Doctrine (ship this first)**
1. Write `references/seven-shadow-doctrine.md` — the REAL narrative doctrine for all 7 shadows
2. Each shadow gets: a NAME (not a corporate label), a PHILOSOPHY (2-3 paragraphs of actual belief), KEY PRINCIPLES (3-5 rules that flow from the belief), and ANTI-PATTERNS (what violating this shadow looks like)
3. This file should be readable, quotable, and valuable even if someone never uses the CLI

**Phase 2: The CLI Experience**
1. `7s doctrine` — prints the doctrine beautifully in the terminal
2. `7s shadow-gate` — runs evaluation with STYLED output (not JSON dumps)
3. Output shows per-shadow pass/warn/block with the shadow's name, a one-line verdict, and a "how to fix" hint
4. Colors, spacing, hierarchy. This is brand expression.

**Phase 3: The Policy Engine**
1. v3 schema for policy configuration
2. Per-shadow evaluators (the actual check logic)
3. Graduated enforcement using branded stage names
4. Simple exception mechanism (check + reason + expiry, that's it)

**Phase 4: The Integration**
1. CI workflow templates
2. PR template updates
3. Branch protection docs
4. Migration tool from v2 (only if v2 actually has users who need it)

### The Seven Shadows — Upgraded Names & Philosophies

The names should evoke what they protect, not describe a category:

| Current (Corporate) | Proposed (Doctrine) | Core Belief |
|---------------------|--------------------|-|
| Security | **The Watcher** | Nothing enters the gate unexamined. Trust is verified, never assumed. |
| Access | **The Gate** (Accessibility) | Every user deserves the full experience. If someone can't use what you built, you didn't finish building it. Screen readers, keyboard nav, ARIA, contrast — no one gets left out. |
| Testing | **The Proving Ground** | Hope is not a strategy. If you can't demonstrate it works, you don't know it works. |
| Execution | **The Forge** | Shipping is a discipline, not an event. Unresolved risk doesn't merge — it waits. |
| Scales | **The Architect** | Complexity is the enemy of reliability. What can't be reviewed in one sitting can't be trusted. |
| Value | **The Oracle** | Every review should teach something. Generic praise is silence wearing a mask. |
| Aesthetics | **The Standard** | Consistency isn't vanity — it's trust. Code that looks maintained IS maintained. |

> NOTE: These are proposals. Indra has the final call on names. The point is: each shadow should feel like a DISCIPLINE with a worldview, not a checkbox category.

### What Gets CUT from V3
- Anti-gaming clauses (premature)
- Approver field on exceptions (over-engineered)
- Hybrid Guard + Sentinel merge (save for V4)
- Migration script (no v2 users need it yet)
- Preview environment scripts (nice-to-have, not V3)

### What Gets ADDED to V3
- Branded enforcement stages (not monitor/partial/full — use the lore)
- CLI output styling guide (colors, formatting, the feel)
- A "quickstart doctrine" — 1-page version someone can read in 2 minutes
- Connection to broader Sovereign ecosystem (this is a kingdom, not a standalone tool)

---

## Summary

The original plan is a solid ENGINEERING plan. It's missing the PRODUCT plan. The doctrine content — the actual words, the philosophy, the beliefs — is the thing that makes people care. The schemas and evaluators are just delivery mechanisms.

**Ship the soul first. Ship the plumbing second.**

Write the doctrine so good that someone reads it and changes how they think about code quality. THEN build the tool that enforces it. That order matters.
