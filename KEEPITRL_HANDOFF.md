# KeepItRL — Project Handoff for Claude Code

> Context file summarizing planning conversations with Claude (Nov 15–23, 2026).
> Give this to Claude Code at the start of a session so it can pick up where we left off.

---

## 1. Project in one paragraph

A blog/website that works through **Sutton & Barto, *Reinforcement Learning: An Introduction* (2nd ed.)** chapter by chapter, with:
- plain-language explanations,
- **exercise solutions**,
- **animations / interactive visualizations**,
- **self-written, from-scratch code** that readers can run to verify concepts,
- "beyond the book" sections stretching ideas to real-world uses (LLMs, robotics, games, etc.).

**Scope — IMPORTANT for site design:** Sutton & Barto is only the **starting point** to build RL foundations. The project will then move into **state-of-the-art research** (deep RL, RLHF / RL for LLMs, robotics, etc.) and open/unknown problems. Design the site for growth: organize content into **tracks/series** (e.g., "Foundations: Sutton & Barto" as the first track, later tracks for SOTA topics, paper walkthroughs, experiments), with tags/topics, not a fixed book-chapter-only structure. Navigation, URLs (e.g., `/foundations/ch02-bandits`, `/papers/...`) and content collections should accommodate this from day one.

It is a **portfolio + learning project**. The author wants to come across as someone who read the book thoroughly, solved it, and built a good reference/study guide — **not** someone who prompted an AI to rewrite the book.

---

## 2. Decisions made so far

| Topic | Decision / current plan |
|---|---|
| Name | **KeepItRL** (from "keep it real"). Other shortlisted RL-containing names: TheRLWorld, RLIRL ("RL in real life"), TheRLDeal, RLTalk, GetRL, RLySimple, ExploRL, RLPearls. Earlier non-RL ideas: ReturnToGo, EpsilonGreedy, ExploreExploit, BellmanBytes, TrialAndError.ai. |
| Domain | **keepitrl.com — PURCHASED.** Avoid hyphens; avoid using "Sutton & Barto" / book title in the domain. |
| GitHub Pages fallback | `keepitrl.github.io` requires owning GitHub account/org named `keepitrl` (availability not verified — check github.com/keepitrl). Suggestion: create a free **organization** named `keepitrl`. |
| Static site generator | **Astro + MDX** (chosen over Hugo because of the need for embedded interactive components/animations). |
| Hosting | **Cloudflare Pages** (free, unlimited bandwidth), auto-deploy from GitHub. Alternatives considered: GitHub Pages, Netlify, Vercel (Hobby = non-commercial). |
| Runnable demos | Static hosting can't run server code → use **Colab notebook links** and/or **in-browser JS / Pyodide**. |
| Math | Needs LaTeX rendering in posts (e.g., KaTeX via remark-math/rehype-katex in Astro). |

### Setup steps (GitHub → Astro → Cloudflare Pages → domain)
1. Install Git, Node.js LTS, VS Code. Accounts: GitHub (optionally org `keepitrl`), Cloudflare.
2. Create public GitHub repo `keepitrl` (with README), clone it.
3. In repo: `npm create astro@latest site -- --template blog`, then `cd site && npm install remark-math rehype-katex`. Create top-level `rl/`, `notebooks/`, `data/`.
4. `npm run dev` → localhost:4321. Commit & push.
5. Cloudflare → Workers & Pages → Create → Pages → Connect to Git → pick repo. Build: preset Astro, command `npm run build`, output `dist`, **root directory `site`**. Deploy → `*.pages.dev`.
6. Buy `keepitrl.com` (Cloudflare Registrar, or elsewhere + switch nameservers to Cloudflare).
7. Pages project → Custom domains → add `keepitrl.com` and `www.keepitrl.com`. HTTPS automatic.
8. Set `site: 'https://keepitrl.com'` in `site/astro.config.mjs`.

### Build & publish flow (target)
**One-time setup**
1. GitHub repo + Astro project (blog template, MDX, math support).
2. Connect repo to Cloudflare Pages.
3. Point custom domain at it.

**Per post**
1. Write `chapter-N-<slug>.mdx` (+ animation components, images).
2. Preview locally: `npm run dev` (localhost:4321).
3. `git push` → Cloudflare builds and publishes automatically (~1–2 min).

---

## 3. Project charter — rules Claude must follow

(Full charter also lives in a Claude doc: "KeepItRL — Project Charter".)

### Goals
1. Maximum learning and up-skilling for the time invested.
2. Demonstrate sincerity and hard work.
3. Storytelling and presentation that hook readers.

### Division of labor — IMPORTANT FOR CLAUDE CODE
| Area | Author | Claude |
|---|---|---|
| Core RL code (algorithms, environments, experiments) | **Writes all of it from scratch** | **Review only** — point out bugs, edge cases, clarity issues. Do **not** write or rewrite the core RL code. |
| Visualizations / animations / site infrastructure | Writes any **RL logic behind them** (agents, environments, algorithms) from scratch | **Builds** the interactive visualizations, animations, GIFs, Astro components, site setup, deployment config. Reviews (never writes) the RL logic. |
| Article drafts | **Writes every first draft** | **Critique only** — gaps, errors, unclear passages. Do **not** rewrite prose. |
| Exercise solutions | **Solves every one first** | Hints only when asked; check finished answers |
| Final edits | Makes every change | Suggests, never rewrites |

### Rules
**Learning**
- Solve before asking. Claude gives hints, not first solutions.
- Claude is a critic, not a ghostwriter.
- Closed-book test: if the author can't explain it without the book, re-read.

**Sincerity**
- **Do NOT reproduce the book's figures** — no need to repeat what the book already offers.
- **Build what a static book can't:** interactive diagrams, animations, GIFs driven by real code, where readers take actions and see effects (move the agent, tweak epsilon/gamma, step through value iteration). Claude Code builds these thoroughly; any RL logic behind them is written by the author first.
- Public repo with frequent, honest commits.
- Every chapter has a **"What tripped me up"** section.
- Every post has an **AI-use note** (what is the author's vs. AI-assisted).
- **Animations must be driven by the author's real code output** — never idealized/faked data.

**Storytelling**
- Open every chapter with a hook (question, puzzle, real scenario).
- Close with **"Beyond the book"** (LLMs, robotics, games…).
- Exercise solutions behind **spoiler toggles**.

**Sustainability & integrity**
- Steady cadence (~1 chapter / 2 weeks).
- Time-box polish; published beats perfect.
- Respect the book: paraphrase, don't copy text; redraw figures with own code; link the official free PDF.

### Per-chapter checklist
- [ ] Read chapter fully with notes
- [ ] Implement algorithms from scratch
- [ ] Design the chapter's interactive demos (what the reader controls, what they should notice)
- [ ] Solve all exercises alone → Claude checks
- [ ] Write first draft (hook, concepts, code walkthrough, "What tripped me up", "Beyond the book")
- [ ] Claude critique pass → author revises
- [ ] Claude Code builds the interactive visualizations on top of the author's RL code
- [ ] Add Colab link, spoiler toggles, AI-use note
- [ ] Commit, push, publish

---

## 4. Suggested next steps (where to pick up)

1. ~~Buy `keepitrl.com`~~ (done). Optionally claim GitHub org `keepitrl`.
2. Claude Code: scaffold the **Astro + MDX** site — track/series-based content structure (Foundations first, room for SOTA tracks), blog layout, KaTeX math, a reusable `<Spoiler>` component, an `<AIUseNote>` component, a pattern for embedding interactive animation components that load data (e.g., JSON/CSV) exported from the author's Python code.
3. Suggested repo layout (to confirm with author):
   ```
   keepitrl/
   ├── site/            # Astro project (Claude builds)
   ├── rl/              # author's from-scratch RL code (Claude reviews only)
   │   ├── ch02_bandits/
   │   └── ...
   ├── notebooks/       # Colab-ready notebooks
   └── data/            # experiment outputs that feed the animations
   ```
4. Set up Cloudflare Pages deployment from GitHub + custom domain.
5. Start Chapter 1/2 following the per-chapter checklist.
