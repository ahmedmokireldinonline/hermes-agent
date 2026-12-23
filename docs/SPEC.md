# Hermes Agent console: specification

**Status:** specification written from the interactive prototype at [`docs/prototype/`](prototype/) (live: <https://ahmedmokireldinonline.github.io/hermes-agent/prototype/>). Anything marked **planned** is not in the prototype and is not in the current code.

**Owner and design:** Ahmed El Sayed.

## 1. What the console is

A control surface for a fleet of agents working at the same time. One screen shows every agent that is running, what task it holds, which model it runs on, what it has spent, which browser it is driving, and how to stop it. It is not a chat window and not a single-run queue.

The console is the operator's view. The work itself (routing, tools, browser, model calls) stays in the backend.

## 2. Agents

An agent is one task with one state. The prototype shows four, and the shape holds for any number.

| Field | Meaning |
|---|---|
| Name | Human label for the task, not the role |
| Role and model | Which specialist role runs it and which model backs that role |
| Task | The goal in one line |
| State | `idle`, `running`, `waiting`, `done`, `stopped`, `limit reached`, `ceiling reached` |
| Steps | The ordered steps of this run, each with a state |
| Cost | Accumulated cost of this agent for this run |

Roles come from `prompts/roles.txt`: planner, reasoner, coder, arabic, vision, tools, critic, fast. Model bindings come from `config/models.open.yaml` through the `lite`, `balanced` and `quality` profiles.

## 3. Parallel runs

Every agent advances independently. One agent waiting on a person does not block the others, and stopping one leaves the rest running.

- Each agent has its own step cursor, its own cost accumulator and its own browser session.
- The console polls agent state and renders all of them at once; there is no single "current run".
- A task submitted while the daily ceiling is reached stays queued and starts nothing. **Planned:** a queue view for those.
- **Planned:** a concurrency limit per workspace, so a large fleet cannot exhaust the machine.

## 4. Browser control per agent

Each agent drives its own browser, not a shared one.

- Its own **profile** (separate cookie jar and storage), so two agents can be signed into two different accounts of the same site.
- Its own **extension** loaded into that profile, which is what gives the agent page control.
- Its own set of **tabs**, listed on the agent card with the page it is on right now.
- **Take over** hands that agent's browser to the person: the agent pauses, the operator drives, and Release returns control. The prototype opens the agent's browser window for this.

There is no restriction on which site an agent may drive in the private build. **Planned:** per-agent domain policy for client installs, off by default.

**Planned for a real build:** one isolated browser process or container per agent, profile directories on disk, extension installed per profile, and a hard rule that two agents never share a profile.

## 5. Approvals

Approvals are a switch the owner controls, not a rule baked into the product.

- **Off (private build):** agents act without asking. A write step runs like any other step.
- **On (client build):** a write step stops the run, the agent moves to `waiting`, and the console shows exactly what will be sent, with Approve and Deny. Approve continues the run from that step; Deny stops the agent.
- The prototype demonstrates both states on the same running fleet.

**Planned:** a durable approval queue, so an approval survives a console reload, plus an auto-deny timeout that is configurable rather than fixed.

## 6. Limits and policies

Nothing is limited by default. Each limit is a switch the owner turns on.

| Policy | Default | Behaviour when on |
|---|---|---|
| Approvals | off | Writes wait for a person |
| Step limit | off | An agent pauses at the configured step count and reports `limit reached` |
| Tool restrictions | off | Named tools are withheld from agents; every tool is available when off |
| Daily spend ceiling | **always on** | New work does not start once the day's spend would pass the ceiling |

The daily spend ceiling is the one rule that cannot be switched off, because it protects the owner's money rather than constraining the agent.

## 7. Stop controls

- **Stop, per agent:** the agent stops immediately, its state becomes `stopped`, and the rest of the fleet keeps running.
- **Stop all:** every running or waiting agent stops in one action.

Both are always visible: Stop on each card, Stop all in the header. Stopping is not a pause; the run does not resume where it left off. **Planned:** a pause that can resume.

## 8. Spend

- Each step records its own cost, taken from the model gateway's token counts and the model's price.
- An agent's card shows its own total; the header shows the day's total against the ceiling.
- The prototype uses mock numbers. A real build must read cost from the gateway, not estimate it in the UI.

## 9. Schedule

Each agent can be attached to a schedule (in the prototype: every 30 minutes, every 2 hours, every 6 hours, daily at 08:00), and the card shows when it next fires. Scheduled work enters the fleet as a normal agent run, with the same stop control and the same spend accounting.

**Planned:** a schedule editor, catch-up behaviour after downtime, and a per-schedule ceiling.

## 10. Trace

Every step of every agent is recorded with role, model, tokens in and out, cost, duration, the tool call with its arguments, and the exact error text when a step fails. The prototype shows the per-step states; the repository's `/audit-events` and `/metrics` endpoints already hold the raw record.

## 11. Data model, for a build

**Planned**, shaped to match the prototype:

- `agents`: id, name, role, model profile, task, schedule, state, created_at.
- `runs`: id, agent_id, state, started_at, ended_at, cost_total, stop_reason.
- `steps`: id, run_id, index, kind (read, model, write), tool, arguments, model, tokens_in, tokens_out, cost, duration_ms, state, error.
- `browser_sessions`: id, run_id, profile_path, extension_version, tabs, current_url, taken_over_by, taken_over_at.
- `approvals`: id, run_id, step_id, payload, state (pending, approved, denied, expired), decided_by, decided_at.
- `policies`: workspace_id, approvals_on, step_limit_on, step_limit, tool_restrictions_on, daily_ceiling.
- `spend`: workspace_id, day, cost_total.

## 12. What a real build still needs

1. A backend that owns agent state, so the console is a view and not the source of truth.
2. Per-agent browser isolation with real profiles and the extension wired per profile.
3. Cost metering read from the model gateway, per step.
4. A durable approval queue and a durable schedule runner.
5. Authentication and per-workspace policy storage.
6. Streaming state to the console instead of polling.
7. The hardening already listed in the README before anything is exposed beyond a trusted network.

## 13. Out of scope

Licensing, self-serve signup, pricing and payments are deliberately not part of this console. Installation is done by the owner, in person, and the product is presented as an installed system rather than a sign-up service.
