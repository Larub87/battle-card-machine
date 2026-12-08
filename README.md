# Battle Card Machine

A competitive intelligence method for B2B product marketing, written as Claude skills.
It works in two steps: first a neutral map of a market niche, then a full battle card
package for one company.

By [Purpose & Prompt](https://lauradecastro.substack.com).

**See it in action:** [live example for the CDN sector](https://larub87.github.io/battle-card-machine/cdn-web/)
(sector map and battle cards, in English and Spanish).

## How it works

The method runs in phases. After each phase it stops so a human can review the work.
That review is part of the product: a wrong fact in a competitor profile ends up in
every card, the manual and the web.

**Step 1 · Sector map.** A neutral portrait of a niche. No favourite, no winners,
only fundamentals.

**Step 2 · Client battle cards.**

1. One profile per competitor
2. Profile of the company we defend
3. The 12 battle cards (Klue order, FIA framework: fact, impact, act)
4. Optional: 4 win-loss cards, only with internal CRM and interview data
5. One unified manual
6. One navigable web page

## The skills

| Skill | What it does |
|---|---|
| [battle-card-machine](skills/battle-card-machine/SKILL.md) | Runs the whole project phase by phase. Start here. |
| [battle-card-style](skills/battle-card-style/SKILL.md) | The writing style every deliverable follows. |
| [competitive-map](skills/competitive-map/SKILL.md) | Neutral map of a niche (step 1). |
| [competitor-profile](skills/competitor-profile/SKILL.md) | Fact-based profile of one competitor. |
| [own-company-profile](skills/own-company-profile/SKILL.md) | Profile of the company we defend. |
| [battle-cards](skills/battle-cards/SKILL.md) | The 12 battle cards of the playbook. |
| [win-loss-cards](skills/win-loss-cards/SKILL.md) | 4 cards built only from internal deal data. |
| [battle-card-manual](skills/battle-card-manual/SKILL.md) | Merges profiles and cards into one manual. |
| [battle-card-web](skills/battle-card-web/SKILL.md) | Turns a manual or a map into a one-page website. |

There is also one agent, [competitor-researcher](agents/competitor-researcher.md).
It writes one competitor profile, so several can run in parallel. Agents only work in
Claude Code.

## Rules that don't bend

- Nothing is invented. Data that isn't public is marked "not published".
- Our own prices are always "to be validated".
- Competitor strengths are stated plainly.
- Win-loss cards are never built from public research.

## Language

The skill instructions are written in Spanish. The deliverables come out in Spanish
or English: the method asks at the start.

## Use them

Read any skill here on GitHub. To use one, copy its folder into your Claude skills
(in Claude Code, `~/.claude/skills/`) or upload it in Claude.

## License

Created by Laura de Castro ([Purpose & Prompt](https://lauradecastro.substack.com)).

Released under [CC BY 4.0](LICENSE): you can use, adapt and share it, including
for commercial purposes, as long as you credit the author.
