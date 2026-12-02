# Claude Code Auto-Compact: Safety Net, Not a Plan

Did you know?

Claude Code is moving auto-compact from 1M to ~400k on most 1M models.

For me it's a safety net, not a plan: I end sessions at task boundaries and start fresh. None of my last 714 hit 400k.

Each turn re-sends the whole context, so bigger sessions cost more.

![](261.png)

<!--
Auto-compact: safety net, not a plan

Ask Claude Code how big your sessions really get:

❯ How many of my past sessions went
  over 400k tokens of context?

My last 714 sessions, peak context:

77k median
339k largest
0 over 400k

See or change your limit: /autocompact

⚠️ Bigger sessions cost more:
every turn re-reads the whole context, even if cached
-->

---

How I checked: Claude Code read the session logs in ~/.claude/projects and took each session's largest context. That's 714 sessions since Oct 6, main sessions only (no subagents).

/autocompact shows a slider from 100k to 1M, plus auto (the default for your model).

| Previous | Next |
| -------- | ---- |
| [Check Your Gradle, AGP and Kotlin Versions](../0260-check-gradle-agp-kotlin-versions/index.md) | |

<!-- TWITTER|https://x.com/biz84/status/2128073918116434337 -->
<!-- LINKEDIN|https://www.linkedin.com/feed/update/urn:li:activity:7533839964472692736/ -->
