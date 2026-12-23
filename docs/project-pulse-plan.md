# Project Pulse implementation plan

## Goal

Build a small, static Project Pulse dashboard that helps contributors scan project names, owners, status, recent activity, priority or risk, and a short summary. Use the existing brief and agent workflow; no framework or dependency setup is indicated.

The Planner agent could not be launched because its requested model is unsupported. This plan is a researched fallback based on the repository brief, agent definitions, exercise steps, and validation workflow.

## File ownership

| File | Owner | Scope |
|---|---|---|
| `app/index.html` | **Coder** | Create the “Project Pulse” page, link the stylesheet, load `project-data.json`, and render one `.project-card` per project. Show name, owner, status, recent activity, priority, and summary. |
| `app/styles.css` | **Designer** | Define the dashboard’s visual hierarchy, responsive layout, readable spacing, status and priority treatments, and accessible contrast. Include `.dashboard` and `.project-card` selectors, plus polished card styling such as `border-radius` and `box-shadow`. |
| `app/project-data.json` | **Coder** | Supply a top-level `projects` array. Each object must include `name`, `owner`, `status`, `recentActivity`, and `priority`; include `summary` to meet the brief’s contributor-friendly summary requirement. |
| `.vscode/launch.json` | **Coder** | Add strict JSON for **Run Project Pulse Dashboard**. Serve from `app/` using `python3 -m http.server 5500`, set the working directory to `${workspaceFolder}/app`, and open `index.html` rather than the directory root. |
| `docs/project-pulse-plan.md` | **Orchestrator** | Save and coordinate this plan; no app implementation belongs here. |

## Agent responsibilities

- **Orchestrator:** Assign the file scopes above, pass the agreed data and markup contract between agents, sequence dependent work, and verify the integrated app.
- **Planner:** Normally identifies phases, ownership, dependencies, and risks before implementation. In this run, use this fallback plan because the configured Planner model is unavailable.
- **Designer:** Own `app/styles.css`; establish the visual and accessibility direction, including responsive behavior and clear status/priority cues. Do not edit the Coder-owned files.
- **Coder:** Own `app/index.html`, `app/project-data.json`, and `.vscode/launch.json`; integrate the page with the stylesheet and data, then validate the implementation. Do not edit the Designer-owned stylesheet.

## Ordered phases and dependencies

1. **Agree on the contract — Orchestrator, Designer, Coder.** Confirm the required project fields, optional `summary`, card content, CSS hooks, and launch behavior. This is a prerequisite for parallel implementation.
2. **Build independent files in parallel.**
   - Designer creates `app/styles.css` against the agreed `.dashboard` and `.project-card` hooks.
   - Coder creates `app/project-data.json` and `.vscode/launch.json` against the agreed schema and launch requirements.
   These tasks can run in parallel because they have distinct file ownership and rely on the same agreed brief, not on each other’s output.
3. **Integrate the page — Coder, after Phase 2.** Create `app/index.html` to consume the JSON and stylesheet. This must follow the contract and file creation so selectors, field names, and references line up.
4. **Verify the integrated dashboard — Orchestrator with Designer and Coder as needed.** Check data-to-card rendering, styling, accessibility, and the actual VS Code launch behavior. Fix issues within the owning agent’s scope.
5. **Report results and unresolved questions.** Summarize what was built, what was tested, and any remaining limitations.

Do not run implementation phases concurrently if file ownership overlaps or if the HTML’s data/CSS contract is still undecided.

## Risks and edge cases

- A browser may block fetching JSON when `index.html` is opened directly as a `file://` URL. Test through the configured HTTP server.
- Port `5500` may already be occupied. Confirm the launch reports a clear failure or document how to resolve the conflict.
- A server launched from the repository root may show a directory listing. Set `cwd` to `app/` and open `/index.html`.
- The devcontainer lists GitHub and GitHub Actions extensions, but does not explicitly list a Python extension. Avoid assuming one is installed; verify that the launch configuration can run `python3 -m http.server` in this environment.
- Handle an empty `projects` array and failed or invalid JSON fetch with a readable message rather than a blank dashboard.
- Render project values as text, not executable HTML. Use semantic headings and readable status labels; do not rely on color alone to convey status or priority.
- The step-3 workflow checks required file paths and key phrases, valid JSON, and selected CSS/HTML hooks. Passing those checks does not prove that the page renders correctly or that launch works.

## Validation expectations

1. `python3 -m json.tool app/project-data.json` succeeds; verify each entry includes the required fields and a non-empty contributor-friendly summary.
2. `python3 -m json.tool .vscode/launch.json` succeeds; verify the exact launch name, `app/` working directory, server command, and `index.html` URL.
3. Confirm `app/index.html` references `styles.css` and `project-data.json`, and visibly renders project cards with status, recent activity, priority, and summary.
4. Confirm the stylesheet includes `.dashboard`, `.project-card`, `border-radius`, and `box-shadow`, and check small-screen layout and contrast.
5. In VS Code, run **Run Project Pulse Dashboard**. Verify the browser opens the dashboard—not a directory listing—and that project data loads. Check at least the empty-data or fetch-error behavior if practical.
6. Confirm the repository’s Step 3 workflow checks pass. Treat `scripts/validate-exercise.sh` cautiously: it includes a template-only assertion that learner output files are not tracked, so it may fail after those files are added or committed.

## Assumptions and open questions

- Assume project examples can be representative sample data; the brief supplies no real project records.
- Assume the required five fields plus `summary` are sufficient; no filtering, sorting, or other interactions are requested.
- Confirm whether the team wants “priority” and “risk” treated as one shared label or shown separately. The brief and data contract specify `priority`.
- Confirm the preferred visual theme and number of sample projects with Mona if those decisions matter; otherwise, Designer can choose a restrained, accessible default.
