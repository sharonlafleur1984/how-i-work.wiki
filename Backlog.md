# Backlog

**Last updated:** October 19, 2026

Ideas for the process, skills and templates in how-i-work. Each one is researched before it comes to Sharon for a decision. Decided ideas move to the skill or template they change.

<details>
<summary><strong>Decided</strong> (none yet)</summary>

Nothing decided yet.

</details>

<details>
<summary><strong>Ideas</strong> (1)</summary>

| # | Problem | Recommendation | Status |
|---|---|---|---|
| 1 | "First" gets read as "blocks the most," not as the roadmap order | Add one line to product-manager, section 8 (Tasks) | Researched: ready for you |

<details>
<summary><strong>1. Say what "first" means when ordering work</strong></summary>

**The problem:** product-manager says how to link blockers, but not what "first" means across a plan. Claude called a component "first to build" because it blocked the most issues, when the roadmap and milestones put other work ahead of it.

**Why it matters:** "first" is the one word a reader acts on. If it points at the wrong work, the plan looks like it changed when it didn't.

**Options:**
1. **Add one line to section 8 (Tasks):** "What comes first follows the roadmap and milestone order. A task that blocks many others comes first within its milestone, not across the plan."
2. **Add the rule to section 5 (Milestones)** instead, since milestone order sets the plan's order.
3. **Leave it out** and rely on the roadmap being read first.

**Evidence:** on Oct 19, 2026, in the [Lantern design system](https://github.com/sharonlafleur1984/lantern-design-system) planning work, Claude named the Icon set "first to build" because it blocked 16 issues. The component page template, aiming for Oct 22, was first by milestone date. Sharon caught it. The fix was [lantern-design-system #79](https://github.com/sharonlafleur1984/lantern-design-system/pull/79).

**Recommendation:** option 1. Section 8 is where blockers are already covered, so the rule sits next to the rule it limits.

**Caveat:** if the change lands, update the public copy in `skills/product-manager/SKILL.md` too and add a change-log line, as section 14 says.

</details>

</details>
