# Hermes Agent: interface proposal

**Status:** design proposal. This folder holds rendered screens, not application code. Nothing here changes the running product. The working dashboard that ships today is served by FastAPI at `/dashboard/`.

> **Read this first.** The design has moved on from the single-run screens below. The current direction is the agent console in [`docs/SPEC.md`](SPEC.md) and the working prototype at <https://ahmedmokireldinonline.github.io/hermes-agent/prototype/>: several agents running in parallel, each with its own browser profile and extension, approvals as a switch the owner controls (off in the private build), no step cap and no blocked tools by default, and one daily spend ceiling that is always on. Where screens 1-10 below show a hard 6-step cap, a locked tool or a single run at a time, the console supersedes them. The two console stills at the top of `docs/ui/` (`00-console-en.png`, `00-console-ar.png`) show the current look.

**Design and interface:** Ahmed El Sayed ([@ahmedmokireldin](https://github.com/ahmedmokireldinonline))

The screens in `docs/ui/` are the interface Hermes should have when the roadmap in [README](../README.md#delivery-roadmap) lands. Each one answers a finding from `docs/PROJECT_REVIEW_AND_IMPROVEMENTS.md`, so the design is tied to real work rather than to taste.

| # | Screen | File | Review items it answers |
|---|---|---|---|
| 0 | Agent console (current) | `ui/00-console-en.png` | the console direction in `docs/SPEC.md` |
| 0 | Agent console, Arabic (current) | `ui/00-console-ar.png` | RTL and Arabic-first |
| 1 | Overview (earlier pass) | `ui/01-overview-en.png` | 11, 12, 19 |
| 2 | New task | `ui/02-new-task-en.png` | 9, 18, 20 |
| 3 | Run timeline | `ui/03-run-timeline-en.png` | 22, 18 |
| 4 | Agents and routing | `ui/04-agents-routing-en.png` | 20 |
| 5 | Workflows list and editor | `ui/05-workflows-en.png` | 10, 13, 14 |
| 6 | Tools and approvals | `ui/06-tools-approvals-en.png` | 5, 6, 3, 4 |
| 7 | Models and cost | `ui/07-models-cost-en.png` | 19, 20, 21 |
| 8 | Settings | `ui/08-settings-en.png` | 1, 2, 12, 24 |
| 9 | Overview, Arabic | `ui/09-overview-ar.png` | RTL and Arabic-first review |
| 10 | Run timeline, Arabic | `ui/10-run-timeline-ar.png` | RTL and Arabic-first review |

## What each screen does

**1. Overview.** The first question an operator asks is "is anything broken, and what has it cost me". The overview answers both before anything else: runs in flight, spend today with cost per run, the failure queue with the failing step, the approval queue waiting on a human, and schedule health.

**2. New task.** A task is a goal, a route, a budget and a blast radius. The composer asks for the goal, which specialist role takes it, which model profile backs that role, a hard cost cap, and which tools the run may touch. The cap is part of the submission, not a setting buried elsewhere.

**3. Run timeline.** Every step of a run in order: role, model, tokens in and out, cost, duration, the tool call and its arguments, and the exact error text when a step fails. The 6-step cap is stated on the run itself, because that cap is what silently truncates work today.

**4. Agents and routing.** The eight roles in `prompts/roles.txt` with the model each one is bound to, its lease state, retry count and last failure. Routing shows which role a given task will land on and why, so a wrong route is visible before the run, not after.

**5. Workflows.** The list of saved workflows plus the editor. The canvas is the open-source React Flow editor, the library a build would actually use, so a 6-step workflow is drawn as six nodes with typed handles. Step 06 `email.send` is marked as a write that needs approval, and the red strip states the rule the engine enforces at run time: a workflow cannot be saved with a 7th step.

**6. Tools and approvals.** Every tool with its risk class and scope. `python.run` and `shell.exec` sit in a blocked state with the reason shown ("no sandbox") and cannot be switched on from the interface, which is the honest state until Firecracker or an equivalent isolation layer exists. The approval gate shows the pending write, its exact arguments, who asked for it and the auto-deny timer.

**7. Models and cost.** The three profiles from `config/models.open.yaml` with context window, price per million tokens in and out, and measured cost per run. `config/models.yaml` is flagged as an unused file instead of being trusted silently.

**8. Settings.** Workspace, keys stored by reference only, retention, cost caps, language default and the owner contact block.

**9 and 10. Arabic.** The same two screens fully mirrored: navigation on the right, reading order reversed, and numbers, model names and identifiers kept left to right inside Arabic text.

## The design system

**Palette.** Navy is the surface. Red marks a failure or a destructive action. Gold marks a human decision or money. Turquoise marks live or local state. A colour never means two things.

| Token | Value | Meaning |
|---|---|---|
| navy 950 / 900 / 800 | `#050B16` / `#08101F` / `#0C1728` | page, panel, card |
| red | `#E5484D` | failure, destructive |
| gold | `#FFB224` | human decision, money |
| turquoise | `#12A594` | live, local, running |
| jade | `#30A46C` | success |
| ink / muted / dim | `#E8EDF7` / `#9AA7BE` / `#5F6D85` | text hierarchy |

**Type.** Readex Pro for Latin and Arabic, weights 300 to 600, loaded from `@fontsource/readex-pro` so the interface has no external font request.

**Icons.** Lucide (ISC). Platform logos are the official marks from Simple Icons (CC0 1.0). Trademarks stay with their owners, and every logo is used only to identify the service it belongs to.

**Numbers in Arabic.** Numerals, model names and identifiers carry `direction: ltr; unicode-bidi: isolate`, so `qwen3:14b` and `-6.4%` read correctly inside mirrored text.

## Open-source building blocks

| Library | Licence | Used for |
|---|---|---|
| React Flow (`@xyflow/react`) | MIT | the workflow canvas, nodes, handles, edges |
| Tailwind CSS | MIT | layout and spacing |
| Radix Colors | MIT | palette scale |
| lucide-react | ISC | interface icons |
| Readex Pro | OFL 1.1 | Latin and Arabic type |
| Simple Icons | CC0 1.0 | official platform marks |

## How the screens were produced

The proposal was built as a real interface, not drawn as pictures: a Vite and React project with Tailwind, React Flow and the libraries above, rendered to PNG at 1600x1000 with a 2x device scale (3200x2000) in headless Chrome. That is why the workflow canvas is a working React Flow instance and why the Arabic screens are real mirrored layouts rather than translated images.

## What a build would need next

The design assumes work that is still on the roadmap: an approval UI with a durable queue, per-run cost accounting read from the model gateway, role to role routing surfaced from the router, a sandbox strong enough to unblock code execution, and RBAC for teams. The screens are a target for that work, not a description of what ships today.

## ملخص بالعربية

هذه الصفحة تعرض تصميماً مقترحاً لواجهة Hermes Agent، وليس كوداً جاهزاً. عشر شاشات مرسومة بالكامل: نظرة عامة، إنشاء مهمة، خط زمني للتشغيل خطوة بخطوة، الوكلاء والتوجيه، سير العمل بمحرر React Flow مفتوح المصدر، الأدوات والموافقات، النماذج والتكلفة، والإعدادات، ثم نسختان عربيتان بواجهة منعكسة بالكامل من اليمين إلى اليسار. كل شاشة تعالج بنداً من بنود مراجعة المشروع. التصميم والواجهة: أحمد السيد.
