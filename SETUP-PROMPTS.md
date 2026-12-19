# Setup Prompts

Pick the one that matches you. Copy everything inside the box and paste it into a new chat.

| You are... | Use |
|---|---|
| Using any AI chat: Claude, ChatGPT, Gemini, Grok | **Prompt A: The interview** |
| Using Claude Code, Codex or Cursor with GitHub | **Prompt B: The interview that writes your repo** |
| Already chatting with an AI that knows you well | **Prompt C** first, then A or B to fill the gaps |

Both interviews take about 20 minutes. **Each section of the interview fills one file.**

| Section | Fills |
|---|---|
| 1. Your business | `business-context/business.md` |
| 2. Your brand | `business-context/brand.md` |
| 3. Your voice | `business-context/voice.md` |
| 4. Your offers | `business-context/offers.md` |
| 5. Your goals | `business-context/goals.md` |
| 6. Your team | `business-context/team.md` |
| 7. Your rules | `AGENTS.md` |

---

## Prompt A: The interview (any AI chat)

```
Interview me to build my context layer: seven short files that tell any AI who I am, what I sell, how I sound, who does what and what needs my yes.

The interview has 7 sections. Each section fills one file:
1. Business → business-context/business.md (what the business does, founder story, business model, current priorities, constraints)
2. Brand → business-context/brand.md (identity, mission, descriptor words, how people should feel, brands I sit next to, visual identity with colours and fonts, platforms, brand boundaries)
3. Voice → business-context/voice.md (voice principles, words I use, words I avoid, writing rules, topics I never touch, two or three real samples of my writing, how I sound on each channel)
4. Offers → business-context/offers.md (offer ladder, each offer with price and what's included, ideal customers, their exact words, how they buy, positioning, objections and my answers, proof)
5. Goals → business-context/goals.md (north star, next 90 days, this year, long term, numbers I track, biggest bottlenecks)
6. Team → business-context/team.md (people and roles, AI agents and their jobs, who approves what, tools, weekly rhythm, handoffs)
7. Rules → AGENTS.md (always rules, never rules, what needs my yes before sending, posting, spending, deleting or sharing)

How to run it:
1. Tell me in two lines what will happen and that it takes about 20 minutes.
2. Ask if I have anything to paste first: a bio, a sales page, posts I've written, client results, my goals. Use it so you don't ask what I've already answered.
3. Start each section with its name and the file it fills, like "Section 3 of 7: Voice → voice.md".
4. Ask one question at a time. Mark each one like "Voice, 2 of 5". Give a short example answer so I know what good looks like.
5. If my answer is vague, ask one follow-up at most. If I say skip, put that heading under "Missing information".
6. Use my words. Never invent facts, numbers, prices, clients or results.
7. At the end of each section, show me the finished file as a Markdown block with its file path above it, ask "Anything to add or fix?", then move on.
8. After section 7, ask if I want to add any other file (for example audience, story bank, content pillars, proof). If yes, interview me for it the same way.
9. Finish with every file in one final list, ready to save, with today's date under "Last reviewed". Then tell me how to save them: my private GitHub repository called "context" (made from the template at github.com/elisaelixir/context-layer-template), Notion pages, or an Obsidian folder.

If I stop halfway, tell me to say "continue my context layer" in this chat to pick up where we left off.

Start now.
```

---

## Prompt B: The interview that writes your repo (Claude Code, Codex or Cursor)

Open your AI tool in any empty folder and paste:

```
Build my context layer from the template at github.com/elisaelixir/context-layer-template, in a private GitHub repository of my own.

1. Check the GitHub CLI is installed and signed in (gh auth status). If it isn't, stop and give me the exact steps.
2. Create my private copy: gh repo create context --private --template elisaelixir/context-layer-template --clone. If "context" already exists, ask me before changing it. Then work inside that folder.
3. Read README.md, AGENTS.md and every file in business-context/ so you know the headings.
4. Ask if I have anything to paste first (bio, sales page, posts, results). Use it so you don't repeat questions.
5. Interview me in 7 sections. Each section fills one file: 1 Business → business-context/business.md, 2 Brand → brand.md, 3 Voice → voice.md, 4 Offers → offers.md, 5 Goals → goals.md, 6 Team → team.md, 7 Rules → AGENTS.md. Start each section with its name and file, ask one question per heading, and mark each one like "Offers, 2 of 7" with a short example answer.
6. Replace every "Example:" line with my answers, in my words. Never invent facts, numbers, prices, clients or results. If I skip, move it under "Missing information".
7. At the end of each section, show me a short recap, ask "Anything to add or fix?", then save the file and commit it.
8. After section 7, offer the extra files in templates/more-context/. If I want one, copy it into business-context/ and interview me for it the same way.
9. Push, then show me the repository link and tell me how to connect it to Claude or ChatGPT with their GitHub connector, so every chat can read it.

Never put passwords, API keys or other people's private details in these files.
```

---

## Prompt C: Start from what your AI already knows

Paste this into the AI you use most (ChatGPT and Claude both keep memory). It drafts your files from what it already knows, so the interview is shorter.

```
Using everything you remember about me and my business from our past chats, draft my context layer files: business.md, brand.md, voice.md, offers.md, goals.md and team.md.

Rules:
- Only use things I've actually told you. Mark anything you're unsure of with (check).
- Never invent numbers, clients, prices or results.
- For each file, list what's missing at the bottom under "Missing information".
- Give me each file as its own Markdown block with the file name above it.
```

Then paste those drafts into Prompt A or B and say "start from these drafts".

---

## Prefer to do it by hand?

Open each file in `business-context/`, replace every `Example:` line with your own, and fill the Always and Never sections of `AGENTS.md`. You can edit them right on GitHub.

## Connect it to your AI

| Tool | How |
|---|---|
| **Claude** | Open a Project, choose Add content → GitHub, and pick the `context` repo |
| **ChatGPT** | Connect GitHub in Settings → Connectors (Apps), then pick the repo in a chat |
| **Claude Code / Codex / Cursor** | Open the folder. `AGENTS.md` (and `CLAUDE.md`) load automatically |
| **Grok Bot or anything else** | Upload the files, or paste `AGENTS.md` and the file you need |
