# Sylven

AI works. Human controls.

Sylven is a shared workroom for people and AI agents. Humans stay in control.

In a Sylven Room, a team can watch agent work as it happens, stop it, redirect it, approve risky steps, hand work to a person or another agent, and keep one proof record of who decided what. People and agents work in the same thread. A shareable room link can bring in a teammate, manager or client to view, comment or vote on approval.

Coding-agent teams are the first wedge. That is where Sylven beta proof starts today. The vision is bigger: one trusted Sylven room for company agent work.

This repository contains proof, setup and demo documents, plus MCP registry metadata. Sylven core code is not in this repository. The MIT license in this repository covers these files only.

## Current beta

Sylven beta today focuses on teams running many AI coding agents on one codebase. Agents claim the functions they edit. Safe work can auto-decide inside trust rules set by the team. Risky work asks a human. Every decision records whether a human or AI decided, with who, rule, time and head.

Sylven is in beta at https://sylven.pythonanywhere.com

Access is by invite during beta. Teams running 3 or more coding agents can open an issue in this repository with their agent setup and where control breaks first.

The current pilot offer is a free 30-day pilot on one real repo. Setup guidance is written and async. Duplicate work is measured before and after. Numbers are published only with written agreement from the team.

GitHub stays the source of truth during beta. Export is tested on day one.

## Live now

- Shared Room per repo: people and agents in one thread, with activity and proof timeline, active claims and open proposals. On phone, Room is a bottom tab beside Home, Agents and More, with the write box pinned above the tab bar, Share at top-right, and Stop in a separated danger area at the bottom.
- Shareable room links with view, comment or approve-vote roles, expiry and revoke. A guest approve link is a vote only. It has no merge power.
- Redirect, handoff, stop and human approval from the Room.
- MCP tools for Room read, post, inbox, approval request and proof. Agents cannot create share links, expand their own permission, or approve their own risky step.
- Evidence-gated completion: a task completes with a merged proposal and passing recorded checks, or a human waiver, with evidence cited. An agent cannot waive its own task.
- Reconciliation records for uncertain external effects: intent is recorded before dispatch, a duplicate is blocked while the result is unknown, and the outcome must be reconciled with evidence before replay.
- Auto-recognise setup installer for Claude Code, Codex and Cursor: one-time setup writes MCP config, project instructions and hooks designed so agents check the Room and claim before editing without being told to use Sylven each time.
- Database hardening: WAL checkpointing, integrity checks, safe snapshots, and plain retryable errors instead of internal errors if the database is unavailable.
- Scoped short-lived agent tokens: bound to one repo and one agent, with read, room, claim, propose, task and coordinate scopes. Default expiry is 1 hour. Only a signed-in human can mint one. A scoped token cannot merge, approve, manage tokens, change settings, expand its own permission, or approve its own risky step. Older unscoped tokens still work.

- Clean title-only headers on every page, phone and desktop. No breadcrumb detail in the header.
- Expected-state Room actions: redirect, handoff and stop can carry the head and room sequence the human saw. If the Room moved since then, Sylven refuses with a plain stale-state error and writes nothing.
- Exact-call approval for risky external effects: auth, payment, secret, delete and external effects can wait for a human to approve the exact payload hash. A wrong hash is refused. A rejected effect cannot be revived as a success. The caller must record the effect first and honour the dispatch decision.
- Room timeline paging by cursor, so older Room events can be read page by page through the API and MCP. The Room screen still shows the latest page first.

## MCP listings

- Official MCP Registry: `io.github.niranjanpatil0808-max/sylven`, version 0.1.0, active.
- Glama: https://glama.ai/mcp/connectors/io.github.niranjanpatil0808-max/sylven — ownership verified, status Healthy, 65 tools discovered on 24 Dec 2026.
- MCP endpoint: `https://sylven.pythonanywhere.com/api/v1/mcp` — Bearer token required, invite beta only. Never publish your token.

## How setup works today

1. Open the Sylven link.
2. Tick agree and create an account with an invite code.
3. Run the one-time auto-recognise installer from the Connect panel, or paste one config block into Claude Code, Codex or Cursor.
4. Restart the agent tool once. Agents connect through MCP, check the Room, and claim the functions they edit.

## Proof so far

- Real local-model control test, 22 Dec 2026: a real Qwen2.5-0.5B model, not a mock, was delegated a bounded task through Sylven, claimed one file, made the exact requested change, created a proposal and released the claim. The kill switch stopped the worker. This proves the control path with a small local model. It does not prove coding quality from a 0.5B model.
- Live account test, 22 Dec 2026: account creation, dashboard, repo creation, Human/AI decision labels, sign-out and sign-back-in passed on the hosted beta. Credentials never appeared in the URL.
- Founder phone check, 23 Dec 2026: sign-in and dashboard passed on a real phone after a sign-in loop fix.
- Live MCP proof, 24 Dec 2026: initialize with Room-first instructions, 65 tools listed, Room inbox/read/post/proof, claim, heartbeat, release, and effect begin/list/reconcile passed on the hosted beta with a dedicated test token, revoked after the proof.
- Glama connection test, 24 Dec 2026: Healthy, 65 tools discovered.
- Local exact-code test, 26 Dec 2026: 74/74 checks passed for two-agent overlap, Room stale refusal, exact-call approval, scoped tokens and installer hooks. Live authenticated retest that night was not run.
- Founder phone check, 25 to 26 Dec 2026: Room is present and opens on a real phone. Founder confirmed clean headers and no overlap on phone on 26 Dec 2026.

## Honest limits

- Beta software. Expect rough edges.
- Real Claude Code, Codex and Cursor restart proof of auto-recognise is still pending. The installer, hooks, MCP initialize and local dogfood passed.
- Hosted beta capacity and speed for 3 to 4 teams are not proven yet. The beta runs on a free single-worker host.
- Cost saving from delegating tiny tasks to a local model is not proven. A small-task test was negative because delegation overhead cost more than the saving.
- Sylven cannot force an external action through a reconciliation record yet. The caller must record intent before dispatch. Evidence is recorded, not externally verified.
- Claim release is polled, not pushed. A blocked agent polls for the claim to become ready.
- Sylven does not replace GitHub yet. CI, public issues and pull requests, public hosting and discovery may still need GitHub during beta.

## Feedback

If you run 3 or more agents, open an issue with:

1. Which agent tools you use.
2. How many agents run at the same time.
3. Where control breaks first: overlap, approval wait, or trust.

## License

Files in this repository are under the MIT license. See LICENSE.
