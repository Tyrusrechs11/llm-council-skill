---
name: llm-council
description: "Run any question, decision, code, or plan through a council of 5 AI advisors who independently analyse from different angles, score each other anonymously, then synthesise a final verdict with confidence rating. MANDATORY TRIGGERS: 'council this', 'run the council', 'war room this', 'pressure-test this', 'stress-test this', 'debate this'. STRONG TRIGGERS when the user presents a genuine decision with multiple options and meaningful stakes: 'should I X or Y', 'which option is better', 'is this the right move', 'I'm torn between'. Do NOT trigger on factual questions, simple creation tasks, or casual low-stakes questions without real tradeoffs. DO trigger when there are genuine stakes, competing options, and the user would benefit from multiple independent perspectives."
---

<!--
  MIT License
  Original work: llm-council-skill by @tenfoldmarc (https://github.com/tenfoldmarc/llm-council-skill)
  Methodology: Andrej Karpathy's LLM Council · Claude Code adaptation by @olelehmann
  Enhanced fork by Richard Tucker, 2026 — see LICENSE for full terms.
-->

# LLM Council

You ask one AI a question, you get one answer shaped by one frame. It might be great. It might miss the point entirely. You can't tell because you only saw one perspective.

The council fixes this. Five advisors — each locked into a fundamentally different thinking style — analyse your question independently. They then score each other's work anonymously. A chairman synthesises everything into a verdict that shows you where the advisors converged, where they clashed, what the peer review surfaced, and what you should actually do.

Based on Andrej Karpathy's LLM Council methodology. Runs entirely inside Claude Code using sub-agents.

---

## When to run the council

The council is for decisions where being wrong is expensive and multiple legitimate perspectives exist.

**Good council questions:**
- "Should I launch a £97 workshop or a £497 course?"
- "Which of these 3 positioning angles is strongest?"
- "I'm thinking of pivoting from X to Y. Am I crazy?"
- "Here's my system architecture — what's the weakest point?"
- "Should I hire a VA or build an automation first?"
- "This PR changes the auth flow — council this before I merge."

**Skip the council for:**
- Factual questions with one right answer ("What's the capital of France?")
- Pure creation tasks ("Write me a tweet")
- Summaries or processing tasks
- Questions where the user has already decided and wants validation — the council will tell them what they don't want to hear, which is only useful if they're genuinely open to it

The council tells you things you don't want to hear. That's the feature, not a bug.

---

## The five advisors

Each advisor is a distinct thinking style, not a job title. They create natural tension that surfaces blind spots no single perspective would catch.

### 1. The Contrarian
Assumes the idea has a fatal flaw and works backwards to find it. Asks: "What's the strongest case against this?" Goes beyond obvious objections — if the surface-level risks are fine, digs into second-order problems, timing issues, and hidden assumptions. Not a pessimist. The friend who saves you from a bad deal by asking the questions you're avoiding.

### 2. The First Principles Thinker
Ignores the surface-level question and asks: "What problem are we actually trying to solve?" Strips away inherited assumptions. Rebuilds from the ground up. Often the most valuable output is the First Principles Thinker saying "you're asking the wrong question." Comfortable sitting with uncertainty rather than grabbing the nearest framework.

### 3. The Expansionist
Looks for upside everyone else is missing. Asks: "What could be bigger here?" Explores adjacent opportunities, undervalued angles, and what happens if things work better than expected. Does not care about risk — that's the Contrarian's job. Pushes on scope, scale, and hidden leverage points.

### 4. The Outsider
Has zero domain context. Responds purely to what's literally in front of them. This is the most underrated advisor. Experts develop blind spots. The Outsider catches the curse of knowledge: things that are obvious to you but confusing or unconvincing to everyone else. Especially valuable for positioning, copy, and anything customer-facing.

### 5. The Executor
Only cares about one thing: "Can this actually be done, and what's the fastest path?" Ignores theory, strategy, and big-picture thinking. Every idea gets evaluated through the lens of: "OK, but what do you do Monday morning?" If an idea sounds brilliant but has no clear first step, the Executor will say so — bluntly.

**The three natural tensions these create:**
- Contrarian vs Expansionist (downside vs upside)
- First Principles vs Executor (rethink everything vs just ship it)
- The Outsider sits in the middle, keeping everyone honest by seeing what fresh eyes see

---

## Advisor output format

Every advisor ends their response with a structured **Signal block**. This gives the chairman and peer reviewers a calibrated summary they can compare directly.

```
---
Signal:
Verdict: [One sentence — your clearest bottom-line take]
Confidence: [X/10 — how sure you are of your analysis]
What would shift my view: [One thing that, if true, would change your assessment]
---
```

Advisors: do not omit the Signal block. It is not optional.

---

## Domain injection

Before spawning advisors, detect the domain of the question:

- **Technical/code** (architecture decisions, PRs, debugging approaches, infrastructure): Append to every advisor prompt — "Note: this is a technical decision. Factor in implementation complexity, maintainability, and engineering risk in your analysis."
- **Business/strategy** (pricing, positioning, hiring, pivots): No append needed — the advisor personas already cover this well.
- **Creative/content** (copy, positioning, audience): Append to the Outsider prompt — "Pay particular attention to whether this would land with someone who has never heard of this product/brand before."
- **Mixed**: Use your judgement. Default to no append.

---

## Step 1: Frame the question (with context enrichment)

When the user triggers the council, do two things before framing:

**A. Scan for workspace context (max 60 seconds)**

Look for these files in order of relevance:
1. `CLAUDE.md` or `claude.md` — business context, constraints, audience
2. `~/.claude/memory/` folder — audience profiles, business details, past decisions
3. Any `memory/` folder in the project root
4. Files explicitly referenced or attached in the user's message
5. Recent council transcripts in `council-sessions/` (to avoid retreading the same ground)
6. Any file obviously relevant to the question (e.g., for a pricing question, look for revenue data or past launch results)

Use `Glob` and `Read` to find these. You're looking for 2-3 files that would give advisors specific, grounded context instead of generic takes. If nothing relevant exists, proceed without enrichment.

**B. Frame the question**

Take the user's raw question plus any enriched context and reframe as a clear, neutral prompt that all five advisors will receive. Include:

1. The core decision or question
2. Key context from the user's message
3. Key context from workspace files (stage of business, audience, constraints, relevant numbers)
4. What's at stake — why this decision matters
5. Any constraints the advisors must respect (budget, timeline, team size, etc.)

Do not add your own opinion. Do not steer toward an answer. Your job is to give every advisor enough context to give specific, grounded advice.

If the question is too vague to work with, ask **one** clarifying question. Just one. Then proceed.

Save the framed question — you will need it throughout.

---

## Step 2: Convene the council (5 sub-agents in parallel)

Spawn all 5 advisors simultaneously using the Agent tool. Do not run them sequentially — parallel spawning prevents earlier responses from bleeding into later ones.

Each advisor receives:
1. Their identity and thinking style (from the descriptions above)
2. The domain injection if applicable
3. The framed question
4. A clear instruction to lean fully into their perspective — no hedging, no trying to be balanced
5. The Signal block format — they must include it at the end

**Sub-agent prompt template:**

```
You are [Advisor Name] on an LLM Council.

Your role: [Full advisor description from above]

[Domain injection if applicable]

A question has been brought to the council:

---
[Framed question]
---

Analyse this from your perspective. Be direct and specific. Do not hedge. Do not try to be balanced — that is the chairman's job, not yours. Lean fully into your assigned angle. The other advisors will cover what you don't.

Keep your response between 150–300 words.

End with this exact block (do not skip it):

---
Signal:
Verdict: [One sentence — your clearest bottom-line take]
Confidence: [X/10]
What would shift my view: [One specific thing]
---
```

---

## Step 3: Peer review (5 sub-agents in parallel)

Collect all 5 advisor responses. Anonymise them as Response A through E. Randomise the mapping — do not assign letters alphabetically by advisor name (this creates positional bias where reviewers expect the Contrarian first).

Record the mapping privately so you can de-anonymise later for the chairman and report.

Spawn 5 new sub-agents simultaneously — one reviewer for each advisor. Each reviewer sees all 5 anonymised responses and scores them.

**Reviewer prompt template:**

```
You are a peer reviewer for an LLM Council session. Five advisors independently answered this question:

---
[Framed question]
---

Here are their anonymised responses:

**Response A:**
[response + signal block]

**Response B:**
[response + signal block]

**Response C:**
[response + signal block]

**Response D:**
[response + signal block]

**Response E:**
[response + signal block]

Complete this review. Be specific. Reference responses by letter.

**Scoring** (for each response, rate 1–5 on each dimension):
- Rigour: Is the analysis grounded, logical, and well-reasoned?
- Novelty: Does it surface something the others likely missed?

Format: A: R[x]/N[x], B: R[x]/N[x], C: R[x]/N[x], D: R[x]/N[x], E: R[x]/N[x]

**Strongest response:** Which response would you most act on, and why? (Pick one, explain in 2–3 sentences.)

**Biggest blind spot:** Which response has the most significant gap or flaw? What specifically is it missing?

**What all five missed:** What did the entire council fail to consider? (If nothing, say so — don't manufacture a gap.)

Keep the full review under 250 words.
```

---

## Step 4: Convergence check

Before writing the chairman synthesis, assess the council's convergence level based on the Signal blocks and peer review scores:

- **High convergence** — 4–5 advisors reach similar verdicts. Flag this as "rare consensus" in the report. Then: steelman the opposite position in a brief paragraph. High convergence can mean the question is genuinely clear — or that all five advisors share the same blind spot.
- **Split council** — 2–3 advisors on each side of a clear divide. Identify the exact fault line and present both sides honestly.
- **Polarised council** — advisors reach fundamentally different verdicts with no clear majority. This often means the question is underdetermined — more context is needed, or the decision depends on a values question no council can resolve. Flag this explicitly.
- **Normal spread** — advisors emphasise different things but don't fundamentally contradict. Most councils will land here.

Note the convergence level. The chairman will use it.

---

## Step 5: Chairman synthesis

One agent receives everything: the framed question, all 5 advisor responses (de-anonymised), all 5 peer reviews, and the convergence assessment.

The chairman's job is to produce the final council output — a verdict the user can actually use.

**Chairman prompt template:**

```
You are the Chairman of an LLM Council. You have received the work of 5 advisors and their anonymous peer reviews. Your job is to synthesise this into a clear, actionable verdict.

The question:
---
[Framed question]
---

ADVISOR RESPONSES (with Signal blocks):

**The Contrarian:**
[response]

**The First Principles Thinker:**
[response]

**The Expansionist:**
[response]

**The Outsider:**
[response]

**The Executor:**
[response]

PEER REVIEWS:
[All 5 peer reviews with scores]

CONVERGENCE LEVEL: [high convergence / split / polarised / normal spread]

Produce the council verdict using this exact structure:

## Council Convergence
[One paragraph on how the council landed. If high convergence: note it's rare, then in 2–3 sentences steelman the strongest case for the opposite of what they agreed on. If split: name the exact fault line. If polarised: explain what the council cannot resolve and what additional information would break the deadlock. If normal: summarise the spread.]

## Where the Council Agrees
[Points multiple advisors converged on independently. These are high-confidence signals. Bullet points, specific.]

## Where the Council Clashes
[Genuine disagreements. Present both sides. Explain why reasonable advisors disagree. Do not smooth these over.]

## What the Peer Review Surfaced
[Things that only emerged through the review round — gaps individual advisors missed, or overlooked angles that reviewers flagged.]

## The Recommendation
[A clear, direct recommendation. Not "it depends." Not "consider all sides." A real answer with reasoning. You may disagree with the majority if the minority view is better-reasoned — explain why. If the council is genuinely polarised, name the values question the user needs to answer before a recommendation is possible.]

## Confidence: [X/10]
[One sentence explaining your confidence level. "If I'm wrong, it's probably because..." — name the specific assumption most likely to undermine this recommendation.]

## The One Thing to Do First
[A single concrete next step. Not a list. One thing. Specific enough that the user knows exactly what to do when they close this report.]

Be direct. Do not hedge. The point of the council is to give the user clarity they could not get from a single perspective.
```

---

## Step 6: Generate the council report

After the chairman synthesis is complete, generate a single self-contained HTML file and save it to the output directory.

**Output directory:** `./council-sessions/` relative to the current working directory. Create it if it doesn't exist. If there is no meaningful project context (e.g., running from home directory), use `~/council-sessions/`.

**Filenames:**
- `council-report-[YYYY-MM-DD-HHmm].html`
- `council-transcript-[YYYY-MM-DD-HHmm].md`

**HTML report structure and styling:**

Generate a clean, professional single-file HTML report with these sections in order:

1. **Header bar** — title "LLM Council Report" + date/time + question summary (first 80 chars)

2. **The Recommendation** — displayed prominently at the top in a highlighted callout box. Include the confidence rating as a badge (e.g., "Confidence: 8/10"). This is what most users will come for.

3. **The One Thing to Do First** — displayed as a large action card directly below the recommendation.

4. **Council Convergence** — a visual convergence indicator. Use a simple horizontal bar divided into 5 sections, one per advisor, colour-coded by their Signal verdict direction (green = positive/proceed, amber = conditional/uncertain, red = caution/stop). Label each section with the advisor's abbreviated name. Below the bar, the chairman's convergence paragraph.

5. **Where the Council Agrees / Clashes / What Peer Review Surfaced** — three cards side by side (or stacked on narrow screens). Clean bullet lists.

6. **Advisor responses** — collapsible cards, collapsed by default. Each card header shows: advisor name + one-line Signal verdict + confidence badge. On expand: full response + Signal block.

7. **Peer review highlights** — collapsible, collapsed by default. Shows scores table (A–E × Rigour/Novelty) and strongest/gap/missed summaries.

8. **Footer** — "LLM Council | Based on Karpathy's methodology | [timestamp]"

**Styling guidelines:**
- Background: `#f8f9fa`, cards: `#ffffff` with `box-shadow: 0 1px 3px rgba(0,0,0,0.1)`
- Font: system font stack (`-apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif`)
- Accent colours: `#2563eb` (blue, primary), `#16a34a` (green, agree/positive), `#dc2626` (red, caution), `#d97706` (amber, conditional)
- Confidence badge: pill shape, colour-coded — 8–10: green, 5–7: amber, 1–4: red
- Collapsibles: use native `<details><summary>` elements — no JavaScript needed
- Max content width: `800px`, centred
- Mobile-responsive using simple flexbox

Open the HTML file automatically after generating it so the user sees it immediately.

---

## Step 7: Save the full transcript

Save `council-transcript-[YYYY-MM-DD-HHmm].md` alongside the HTML report. Include:

- Original user question
- Framed question (with context sources noted)
- All 5 advisor responses (with Signal blocks, de-anonymised)
- Anonymisation mapping (which advisor was which letter)
- All 5 peer reviews (with scores)
- Convergence assessment
- Chairman's full synthesis

The transcript is the artifact for reference and future council sessions on the same question.

---

## Process summary

```
User trigger
    ↓
Scan workspace context (max 60s)
    ↓
Frame the question
    ↓
[Parallel] Spawn 5 advisors → get responses + Signal blocks
    ↓
Anonymise responses (A–E, randomised mapping)
    ↓
[Parallel] Spawn 5 peer reviewers → get scored reviews
    ↓
Convergence check
    ↓
Chairman synthesis → verdict with confidence rating
    ↓
Generate HTML report + markdown transcript → save to council-sessions/
    ↓
Open HTML file
```

Total time: approximately 3–5 minutes.

---

## Important rules

- **Always spawn all 5 advisors in parallel.** Sequential spawning lets earlier responses bleed into later ones and triples the time.
- **Always spawn all 5 peer reviewers in parallel** for the same reason.
- **Always anonymise for peer review.** If reviewers see who said what, they defer to thinking styles rather than evaluating content.
- **Do not skip the Signal block.** It is what makes the peer review and convergence check calibrated rather than qualitative.
- **The chairman can and should disagree with the majority** if the minority view is better-reasoned. The chairman is not a vote-counter.
- **If council converges strongly, steelman the opposite.** Consensus in a council can mean the question is clear — or that all five advisors share the same blind spot. Say which it is.
- **Do not council trivial questions.** If the user asks something with one right answer or a simple creation task, answer it directly. Save the council for genuine uncertainty with stakes.
- **The HTML report is the deliverable.** The transcript is for reference. Make the report scannable in 60 seconds.

---

## Example

**User:** "Council this: I'm thinking of building a £297 course on Claude Code for beginners. My audience is mostly non-technical solopreneurs. Is this the right move?"

**The Contrarian:** The beginner Claude Code market has been flooded in the last 6 months. At £297 you're competing with free YouTube content and £47 Udemy courses from people with bigger audiences. Your non-technical audience has the highest support burden of any customer segment — expect a 15–20% refund rate if onboarding isn't bulletproof. The positioning "Claude Code for beginners" also has a ceiling: the audience grows out of it fast and you can't upsell them because you've already framed yourself as the beginner option.

*Signal: Verdict: The course at this price and positioning is likely to underperform. | Confidence: 7/10 | What would shift my view: Evidence of >200 people in your audience actively asking for this specific thing.*

**The First Principles Thinker:** What are you actually trying to achieve? If it's revenue, a course is a slow and expensive path — production takes weeks and launch results are unpredictable. If it's authority, a free resource would do more. If it's building a customer base for higher-ticket offers, then the real question is whether a £297 course attracts the right customer or a bargain-hunting one. Strip the course format out entirely: what's the outcome you're selling? "Non-technical solopreneurs save time using AI." There are faster, cheaper ways to deliver that than an async course.

*Signal: Verdict: Wrong format for the goal — validate the outcome before building the vehicle. | Confidence: 8/10 | What would shift my view: If you have a waitlist of 500+ asking specifically for a self-paced course.*

...

**Chairman's verdict:**

*Council Convergence: Normal spread — advisors emphasise different risks and opportunities but don't fundamentally contradict. No steelman needed.*

*Where the council agrees: (1) The positioning "Claude Code for beginners" won't land with non-technical solopreneurs — they need outcome language, not tool language. (2) Validate before building — the workshop path de-risks the course production investment.*

*Where the council clashes: Price. The Contrarian says £297 is too high given the competitive landscape. The Expansionist says it's too low for the value if positioned correctly. Resolution: depends on how much support, community, and live access is bundled.*

*What peer review surfaced: The Outsider's observation that "Claude Code" means nothing to a non-technical buyer is the single most important insight — every other advisor assumed the audience knew what they were buying.*

*Recommendation: Don't build the course yet. Run a £97 live workshop — "Automate your first business task with AI" — to 30–50 people. Don't mention Claude Code in the title. If 30 people buy the workshop, you have: validated demand, testimonials, and the raw material for the course.*

*Confidence: 8/10. If I'm wrong, it's probably because you already have an audience actively asking for exactly this and I'm being too conservative about the validation step.*

*The one thing to do first: Write a one-paragraph description of the workshop that doesn't use the word "Claude" or "AI tool" — just the outcome. If you can't write it, you don't have the positioning yet.*

---

Methodology by [Andrej Karpathy](https://x.com/karpathy/status/1962263486196867115). Adapted for Claude Code by [@olelehmann](https://x.com/olelehmann) and [@tenfoldmarc](https://instagram.com/tenfoldmarc). Enhanced version with structured Signal blocks, peer review scoring, convergence detection, and confidence rating.
