# How I work with AI coding agents

I use AI coding agents to get more done without lowering the bar: agents do the routine work, and I keep the decisions and the review.
To do that on many projects at once, I built my own tool, agent-board, which runs the agents, brings me the decisions that matter and records what each run did.
For a team, that means faster delivery with the same accountability: I decide what agents may do on their own, and every change can be traced to its task.

## How it works

I use AI coding agents (Claude Code and Codex) every day. **agent-board** is my own project board where agents and I work the same cards.
Its code is private; this page describes what it does and shows it at work.

The screenshots are from the board of this very repository and, for one finished session, from agent-board's own board; this page was written by an agent working a card I wrote.
Names of private repositories are blurred; everything else is as the board shows it.

## What it speeds up

- **I write the card, an agent does the work.**
  A card holds the task, its acceptance criteria and pointers to the code it needs.
  One button starts an agent on it, in its own git worktree or a locked-down container, and it hands back a branch, a pull request and a written resolution.
- **Many cards at once.**
  With parallel runs on, the board predicts which files each card will touch and starts only cards that don't overlap, so they rarely conflict.
- **The routine runs in code, not in prompts.**
  The board fills every mechanical field itself, keeps starting the next todo cards while I leave its switch on, and resumes a session stopped by a quota limit when the limit resets.
- **One place for everything.**
  Every project's cards, questions and running sessions are on one web page, which also works on a phone.

![The board of this repository: backlog, todo, in progress and review, with the running agent on the card for this page](images/working-with-ai-agents/board.png)

## Control and responsibility stay with me

- **I decide what an agent may do alone.**
  Each project has autonomy policies for merging, questions, new cards and changes to the project's intent.
  In this project an agent never merges, asks me about every choice a card leaves open, files its findings as backlog cards, and only proposes changes to the intent.
- **Questions come to me as decisions, not guesses.**
  An agent that needs a decision raises it on its card with options and a recommendation, and the card waits until I answer.
- **The board enforces it, not the agent's memory.**
  An action a policy keeps for me becomes an approval item holding the exact action, and the agent waits for my answer.
  Deleting cards, rewriting pushed history, publishing and handling secrets are always refused.
- **Done means checked.**
  A card cannot go to review until each acceptance criterion is checked and its resolution says what changed, which files and how it was verified.
  I review the pull request; a merge of code through the board first needs a passing test run on exactly what it lands.
- **I see what every run does.**
  The board follows each session's turns, tool calls, tokens and cost, and I can read it as a conversation or send it a message while it runs.

The agent working on this page asked me where it should go and which board to take the screenshots from; my answers went straight back into its session:

![Work log of this page's card: the agent's two questions with options and a recommendation, and my answers](images/working-with-ai-agents/owner-answers.png)

A card waiting for my review, with its pull request, acceptance criteria and resolution:

![A card in review: what to check, the pull request and its diff, three checked acceptance criteria and the resolution](images/working-with-ai-agents/review.png)

## Fewer tokens, less context rot

- **Agents never read or edit the board's files.**
  Each step is one command with short output, which refuses invalid states and prints the next command to run.
- **Just the code a card needs.**
  A card points at files, functions and document sections, and the board resolves them to their current lines without an LLM.
  An agent asks for a file's outline or one function instead of reading a whole file; in runs the board starts, the first whole read of a long file gets the outline instead.
- **Only the context the task needs.**
  A run gets its instructions, skills and tools from the project's tags, not from my personal setup, and settings that leave no choice are applied without being mentioned.
- **Long sessions stay small.**
  The board compacts long-running sessions early, and compacts idle ones while their prompt cache is still warm, so the next wake-up starts from a small context.
- **I can measure it.**
  The board counts what runs put into their context, by tool, command and file, so I can see where tokens go and whether a change helped.

![A finished session on one of agent-board's own cards: turns, tokens in and out, cost and tool calls](images/working-with-ai-agents/session-cost.png)

## What it shows about me

I work with agents the way I would lead a team: clear tasks with acceptance criteria, questions answered by the person responsible, review and tests before anything is merged.
Where the same instruction keeps being needed, I build it into a tool instead of repeating it.

agent-board itself is a Node.js service, CLI and plugins with a React and TypeScript web UI, tested with Node's test runner: 517 commits between 11 and 19 December 2026.
