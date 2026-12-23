# Sylven

AI works. Human controls.

Sylven is a shared workroom for people and AI agents. Humans stay in control.

In a workroom, a team can watch agent work as it happens, stop it, redirect it, approve risky steps, hand work to a person or another agent, and keep one proof record of who decided what. Shared chats keep people and agents in the same thread. A shareable room link can bring in a teammate, manager or client for review and approval.

Coding-agent teams are the first wedge. That is where Sylven beta proof starts today. The vision is bigger: one trusted Sylven room for company agent work.

This repository contains proof, setup and demo documents only. Sylven core code is not in this repository. The MIT license in this repository covers these documents only.

## Current beta

Sylven beta today focuses on teams running many AI coding agents on one codebase. Agents claim the functions they edit. Safe work can auto-decide inside trust rules set by the team. Risky work asks a human. Every decision records whether a human or AI decided, with who, rule, time and head.

Sylven is in beta at https://sylven.pythonanywhere.com

Access is by invite during beta. Teams running 3 or more coding agents can open an issue in this repository with their agent setup and where control breaks first.

The current pilot offer is a free 30-day pilot on one real repo. Setup guidance is written and async. Duplicate work is measured before and after. Numbers are published only with written agreement from the team.

GitHub stays the source of truth during beta. Export is tested on day one.

## How setup works today

1. Open the Sylven link.
2. Tick agree and create an account with an invite code.
3. Paste one config block into Claude Code, Codex or Cursor.
4. Agents connect through MCP and claim the functions they edit.

## Proof so far

- Real local-model control test, 22 Dec 2026: a real Qwen2.5-0.5B model, not a mock, was delegated a bounded task through Sylven, claimed one file, made the exact requested change, created a proposal and released the claim. The kill switch stopped the worker. This proves the control path with a small local model. It does not prove coding quality from a 0.5B model.
- Live account test, 22 Dec 2026: account creation, dashboard, repo creation, Human/AI decision labels, sign-out and sign-back-in passed on the hosted beta. Credentials never appeared in the URL.
- Founder phone check, 23 Dec 2026: sign-in and dashboard passed on a real phone after a sign-in loop fix.

## Honest limits

- Sylven shared chats and shareable rooms are the direction being built. They are not live in beta yet.
- Beta software. Expect rough edges.
- Hosted beta capacity and speed for 3 to 4 teams are not proven yet.
- Live end-to-end MCP token use from an external coding tool is still being proven.
- Cost saving from delegating tiny tasks to a local model is not proven. A small-task test was negative because delegation overhead cost more than the saving.
- Sylven does not replace GitHub yet. CI, public issues and pull requests, public hosting and discovery may still need GitHub during beta.

## Feedback

If you run 3 or more agents, open an issue with:

1. Which agent tools you use.
2. How many agents run at the same time.
3. Where control breaks first: overlap, approval wait, or trust.

## License

Documents in this repository are under the MIT license. See LICENSE.
