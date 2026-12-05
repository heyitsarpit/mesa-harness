# mesa-harness

A mesa harness: a harness that runs inside your agent's harness. Claude Code, Codex and other
Agent Skills-compatible tools are the outer harness that runs the model; this one runs inside
them and gives the agent a way of working. You decide, agents build, and every decision and
result is written down in your project's wiki where the next agent can find it.

This page sets up everything. Give it to your agent, or follow it yourself.

> **Make it yours before you rely on it.** The skills carry one person's preferences: how often an
> agent reviews, which models it picks, when it stops to ask you. Before your first long run, spend
> some time reading the loop `build-a-loop` writes and change what doesn't suit you. Ask an agent to
> amend it for one project, or edit your local copy of the skills for every project; see
> [Make the loop yours](#make-the-loop-yours).

## What you get

| Repository | What it is | Do you need it? |
|---|---|---|
| [skill-suites](https://github.com/heyitsarpit/skill-suites) | The skills agents follow: planning, building, reviewing, verifying | Yes |
| [project-wiki](https://github.com/heyitsarpit/project-wiki) | `wk`, the CLI for the project's wiki of Plans, Tasks and Specs | Yes |
| [lint-bomb](https://github.com/heyitsarpit/lint-bomb) | Oxlint rules and a style guide for Effect TypeScript | Only in Effect TypeScript projects |

The Workflow suite in skill-suites and project-wiki are made to run together. You use two skills
most:

- `collaboration`, for work you do with an agent while you are there: it asks you questions in
  numbered rounds, writes proposals, and records only what you confirm.
- `build-a-loop`, for long work an agent runs on its own: it turns a Plan and an Epic into a loop
  that an orchestrator agent runs, with reviews and stops where it needs you.

Both keep their records in your project's `wiki/`, and `wk` checks them. project-wiki also works
alone, with some changes ([see its README](https://github.com/heyitsarpit/project-wiki#use-it-with-skill-suites)).
lint-bomb is independent of both.

## Set up

These steps use `~/workflow` as the checkout folder; any folder works.

1. Install the prerequisites: Git, Node.js 22.18 or newer with npm, and the
   [nub](https://nubjs.com/docs) toolchain at the pinned version 0.7.5.

   ```sh
   curl -fsSL https://nubjs.com/install.sh | bash -s 0.7.5
   ```

2. Clone the repositories side by side. Keep the checkouts: the skills are read from them by path.

   ```sh
   mkdir -p ~/workflow && cd ~/workflow
   git clone https://github.com/heyitsarpit/skill-suites.git
   git clone https://github.com/heyitsarpit/project-wiki.git
   git clone https://github.com/heyitsarpit/lint-bomb.git   # optional, Effect projects only
   ```

3. Build `wk` and put it on your `PATH`. `npm install -g .` links the command to the checkout, so a
   later `git pull` and `nub run prepack` updates it.

   ```sh
   cd ~/workflow/project-wiki
   nub install --frozen-lockfile
   nub run prepack
   npm install -g .
   wk --version
   ```

4. Set up your project. From its root, create the wiki, point `wk` at the skills with an absolute
   path, and link the skills you call by name:

   ```sh
   wk init
   printf '{ "skills": ["%s"] }\n' "$HOME/workflow/skill-suites/suites/workflow" > wiki/config.json
   npx skills@1.7.2 add ~/workflow/skill-suites/suites/workflow \
     --skill workflow --skill wk --skill collaboration --skill build-a-loop \
     --agent codex claude-code
   wk check
   ```

   Link only these four to start: every linked skill adds to each session's context. The rest are
   read from the checkout when a step needs them.

5. Add the agent instructions to your project: see
   [Recommended agent instructions](#recommended-agent-instructions).

6. Optional:
   - Other skill suites (Effect, Engineering):
     [skill-suites Install](https://github.com/heyitsarpit/skill-suites#install).
   - lint-bomb, in an Effect TypeScript project:
     [its install steps](https://github.com/heyitsarpit/lint-bomb#install-into-a-project).

## Recommended agent instructions

The skills say how work is done. Your agent instructions (`AGENTS.md`, or `CLAUDE.md` in Claude
Code) say how agents work with you, and they apply from the first message, before any skill is
loaded. Add these sections:

| Section | Needed? | Where to get it |
|---|---|---|
| Workflow | Yes | Step 2 of [Set up and start](https://github.com/heyitsarpit/skill-suites/blob/main/suites/workflow/README.md#set-up-and-start) |
| Working with me | Recommended | Below; edit it to taste |
| Working principles | Optional | [Working principles](https://github.com/heyitsarpit/skill-suites/blob/main/suites/workflow/README.md#working-principles) |
| Code style | With lint-bomb | Step 6 of [lint-bomb's install](https://github.com/heyitsarpit/lint-bomb#6-tell-your-agents) |

An agent setting up your project can add them for you: give it this page.

```markdown
## Working with me

Follow the `collaboration` skill whenever I am present. These lines add to it.

### Talking
- Answer the question I asked first. Don't act on it until I say go.
- Be short. The first sentence is the answer, the verdict or the ask; if I stop reading there,
  I still act correctly.
- Handoffs and next steps: 5 to 10 lines, with exact file paths, in order.
- Work on one thing at a time. Tell me about background work only once it has finished.

### Showing designs
- Show code: small, complete before/after examples, written in full with no `…`.
- Mark every keyword as **new**, **renamed**, existing or user-defined.
- List what is added as well as what is dropped.
- Start from where the data comes from: show how a value gets from the real API into ours.
- Test a design against several very different real-world cases, not one example.

### API judgement
- Correctness first, then how easy the code is to read at a glance, then how easy it is for an
  agent to use. Prefer standard upfront contracts to clever hybrids.
- Locality: a property sits next to the thing it describes.
- Don't leak internal wiring (ids, keys, timers) into user code.
- Check prior art before inventing: the libraries we use, and research.
- Question whether each addition is worth it. Cutting scope for correctness is fine.
- Design by convergence: run several review rounds first, then redesign once for every finding,
  instead of patching one finding at a time.

### Decisions and files
- Ask me in numbered rounds: options, before/after, your recommendation. I reply `Q1 A`.
  Record only what I confirm.
- Never present something as decided unless I accepted it. Mark everything else as proposed.
- Before you edit, delete or merge into a Plan, list the change and wait for my yes.
- Put a new idea in a new proposal file; don't overwrite an old one.
- If one of my decisions blocks a correct design, challenge it with a trace, as a question.
- Commit only when I say, in slices: one concern per commit. Never push unless I ask.
- Run the linter and formatter when you finish changing code.

### Agents
- You decide: reviewer findings are advice, and you have the most context.
- Verify every sidecar result yourself before you use it; never accept one on its word.
- An agent starting from scratch gets the problem and its gaps, not the old draft.
- Keep shell commands bounded: a time limit on each, no reads from stdin, and stop every process
  you started.
- Watch usage limits, and check that running agents are making progress.
```

## Use it

Start a session in your project and talk to the agent in plain words, naming the skill.

### Not sure where to start

> Use workflow. What should I run?

> What's next?

`workflow` reads the wiki and recommends the next step. `wk status` and `wk agenda` show the same
from your terminal.

### Work with the agent: `collaboration`

> Use collaboration. I want to add search to this app.

> Use collaboration. Should we cache search results on the client or the server?

> Use collaboration. Write a proposal for replacing the job queue.

The agent answers first and acts only when you say go. Decisions come in numbered rounds, each
with options and a recommendation; reply with `Q1 A, Q2 B`.

### Hand long work to an agent: `build-a-loop`

`build-a-loop` checks that the work has an adequate Plan and an Epic, recommends the first missing
step, and stops. Once both exist, it writes the loop into the Epic. Call it at any of these points:

> Use build-a-loop. I want to add search to this app.

From nothing: it recommends `interview` if your intent is unclear, otherwise `playbook-plan`.

> Use build-a-loop for the Search plan.

A Plan exists: it recommends `to-epic` to write the Epic and its Tasks.

> Use build-a-loop for the SEARCH Epic.

The Epic exists: it writes the loop and shows it to you for approval.

> Use build-a-loop for the SEARCH Epic. Review every two hours, run at most two agents at once,
> never run benchmarks beside other work, and stop for me before any database migration.

The same, with your own review cadence, limits and stops.

> Use build-a-loop to change the SEARCH loop: review every 30 minutes from now on.

A running loop needs a change. It records the change and its reason in the Epic.

Then start, check and stop the run:

> Run the loop in wiki/tasks/SEARCH/epic.task

Starts the run. The agent becomes the orchestrator: it starts other agents and never builds
itself. Send the same line in a new session to resume.

> What's next?

> Pause.

Shows where the run stands, or stops it at a safe point with a note on where to resume.

The full walk-through, from first prompt to running loop, is in the
[onboarding guide](https://github.com/heyitsarpit/skill-suites/blob/main/suites/workflow/ONBOARDING.md#your-first-feature).

### Make the loop yours

The defaults come from the skills: the review cadence and stop rules from `build-a-loop`, the
models and sidecars from `policy-delegation`. They suit the person who wrote them, not
necessarily you. Before you approve an Epic, read its loop (`run`, `instructions`, `cadence` and
`stops` in `wiki/tasks/<EPIC>/epic.task`) and change it until it works the way you do.

**For one project,** ask an agent to amend the loop. It records each change with its source:

> Use build-a-loop to change the SEARCH loop: use Sonnet for building leads, review only at the
> end of each phase, and stop for me before every commit.

**For every project,** change your local copy of the skills in `~/workflow/skill-suites`. Ask an
agent to make the edit:

> Update my local skill-suites: in build-a-loop, make the default review cadence two hours; in
> policy-delegation, allow one sidecar per lead instead of up to four.

The files you are most likely to change are in `suites/workflow/`: `build-a-loop/SKILL.md` (the
rules and their defaults), `build-a-loop/references/template.md` (the loop's shape),
`policy-delegation/SKILL.md` (models and sidecars) and `collaboration/SKILL.md` (how agents work
with you). After an edit:

- Commit it in your checkout, so a later `git pull` merges upstream updates with your changes.
- Run step 4's `npx skills add` again in each project. The four linked skills are copies in the
  project; every other skill is read from the checkout directly.
- An Epic pins the skills revision it was written with, so an existing loop keeps its old rules
  until you ask the agent to move its pin.

## Update

```sh
cd ~/workflow/skill-suites && git pull
cd ~/workflow/project-wiki && git pull && nub install --frozen-lockfile && nub run prepack
```
