# mesa-harness

A mesa harness: a harness that runs inside your agent's harness. Claude Code, Codex and other
Agent Skills-compatible tools are the outer harness that runs the model; this one runs inside
them and gives the agent a way of working. You decide, agents build, and every decision and
result is written down in your project's wiki where the next agent can find it.

This page sets up everything. Give it to your agent, or follow it yourself.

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

5. Add the Workflow section to your agent instructions (`AGENTS.md`, or `CLAUDE.md` in Claude Code).
   Copy it from step 2 of
   [Set up and start](https://github.com/heyitsarpit/skill-suites/blob/main/suites/workflow/README.md#set-up-and-start).

6. Optional:
   - Other skill suites (Effect, Engineering):
     [skill-suites Install](https://github.com/heyitsarpit/skill-suites#install).
   - lint-bomb, in an Effect TypeScript project:
     [its install steps](https://github.com/heyitsarpit/lint-bomb#install-into-a-project).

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

## Update

```sh
cd ~/workflow/skill-suites && git pull
cd ~/workflow/project-wiki && git pull && nub install --frozen-lockfile && nub run prepack
```
