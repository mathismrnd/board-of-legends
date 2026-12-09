# Board of Legends: a Claude Project that turns big decisions into a board meeting

![Status](https://img.shields.io/badge/status-in%20use-brightgreen) ![AI](https://img.shields.io/badge/AI-Claude%20Projects-orange) ![Stack](https://img.shields.io/badge/stack-prompt%20design-blue) ![Setup](https://img.shields.io/badge/setup-5%20minutes-lightgrey)

## At a glance

| | |
|---|---|
| **Problem** | Important decisions (a career move, a launch, an investment) are usually made alone, or with advisers who share the same blind spots. Asking an AI "what should I do?" gets a polite, generic answer that agrees with you. |
| **Solution** | A Claude Project that simulates a board of directors made up of 8 legendary founders and CEOs (Rockefeller, Ford, Gates, Buffett, Jobs, Bezos, Huang, Musk), run by a neutral company secretary who frames the question, picks the right directors, stages real disagreements and writes the minutes. |
| **Outcome** | Every decision goes through the same process: a sharpened brief, opposing views grounded in each leader's documented methods, a vote with stated confidence, a short report and a log entry to review the decision later. |
| **My role** | Solo: process design, persona research, routing and debate rules, factual guardrails, iteration through a critical review. |
| **Try it** | Copy the 3 files of [`claude-project/`](claude-project/) into a Claude Project (setup below), or read a [sample session](examples/sample-session.md). |

## The problem

When I face a decision that matters, I want more than one point of view, and I want them to disagree with each other for good reasons. A real board does that: each member brings their own experience, biases and questions, and the chair still decides.

**What goes wrong with a plain AI chat:**

- **Consensus by default**: the model tends to agree with the framing of the question and with itself.
- **Generic advice**: "test small", "listen to your customers", with no criterion and no deadline.
- **Invented facts**: made-up quotes from famous people, made-up figures about your own situation, outdated legal rules.
- **No memory**: each conversation starts from zero, so nobody checks six months later whether the decision was a good one.

## The solution

Two documents turn Claude into the board's company secretary, and a third one gives it a memory.

| File | Role |
|---|---|
| [`project-instructions.md`](claude-project/project-instructions.md) | Operating rules: the secretary's role, simulation rules, the framing step, 16 session modes, report formats |
| [`context.md`](claude-project/context.md) | The chair's profile (to fill in), 8 director profiles, a routing grid, the board's fault lines, standard line-ups |
| [`decision-log.md`](claude-project/decision-log.md) | The board's memory: one entry per decision, with assumptions, indicators and a review date |

**How a session runs:**

1. **Brief first.** The secretary never convenes anyone straight away. It asks 3 to 5 targeted questions (situation, options, reversibility, constraints, success criteria, gut feeling), then presents a one-screen brief and recommends a format.
2. **Routing.** A grid maps each type of question to a lead director and a second choice; a table of fault lines (risk-taking, margins vs growth, vision vs data…) makes sure every panel contains real tension.
3. **Debate.** Directors speak in their own voice, each grounded in documented episodes from their careers (Jobs cutting Apple's range in 1997, Buffett buying See's Candies, Huang betting on CUDA).
4. **Synthesis.** A short report: recommendation with confidence, agreement, disagreement and the assumption behind it, path with go / no-go milestones, and the precise decision left to the chair.
5. **Memory.** A ready-to-paste log entry. Next time, the secretary reads the log and flags any decision that is due for review.

**Session modes** include a routed one-on-one (`/1-1`), a panel of 3-4 (`/panel`), the full board with a vote (`/board`), a red team (`/redteam`), a pre-mortem (`/premortem`), a duel between two directors (`/duel`), the minority view (`/dissent`), an action plan (`/plan`), an express round (`/express`) and a decision review (`/review`).

**Key design choices:**

- **The chair always decides.** The board recommends, votes and dissents; it never decides.
- **Anti-consensus mechanisms, not just a rule.** Round 1 positions are given independently, the directors furthest from the chair's gut feeling speak first, a challenger is appointed when everyone agrees too fast, a unanimous vote must be justified, and generic advice is explicitly banned.
- **Factual guardrails.** No invented quotes (signature questions are labelled as paraphrases), episodes outside the profiles flagged as "to be checked", every figure about the chair labelled as given, estimated or assumed, and legal or tax rules checked by web search before being cited.
- **Survivorship bias called out.** These leaders are outliers. When advice only works with their capital or their era, the secretary asks for a version at the chair's scale.
- **Blind spots on the record.** Every profile lists the director's known weaknesses (Musk's deadlines, Buffett's distrust of tech, Bezos's tolerance for long losses), and the secretary raises them when they matter.
- **Decision quality ≠ outcome quality.** The review mode asks whether the decision was sound given what was known at the time, and whether the stated confidence was justified.

## Results

- In personal use for my own decisions.
- Version 2 came out of a structured critical review of version 1, which added the decision log, the anti-consensus mechanisms, the factual guardrails and the survivorship-bias check, and made the default report much shorter.

## Setup (5 minutes)

1. In Claude, create a new **Project**.
2. Paste the content of [`project-instructions.md`](claude-project/project-instructions.md) into the project's **Instructions** field.
3. Upload [`context.md`](claude-project/context.md) and [`decision-log.md`](claude-project/decision-log.md) to the project files.
4. Fill in Part 1 of `context.md`, or let the secretary interview you: *"Before our first session, interview me to complete Part 1 of the context, one question at a time, then give me the full Part 1 to paste."*
5. Open a conversation and ask your question in plain language. Type `/modes` to see every format.
6. After each session, paste the log entry into `decision-log.md` and replace the file in the project.

The board answers in the language you write in.

## Repository structure

```
board-of-legends/
├── README.md
├── claude-project/
│   ├── project-instructions.md   # paste into the project's Instructions field
│   ├── context.md                # chair profile + 8 directors + routing + fault lines
│   └── decision-log.md           # the board's memory
└── examples/
    └── sample-session.md         # a shortened, fictional panel session
```

## Disclaimer

This is a thinking tool. The directors are simulations based on publicly available information about the methods and careers of real business leaders. They do not represent the views of those people, who have no connection with this project. Nothing produced by this project is financial, legal or tax advice.
