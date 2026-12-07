# Project Pulse implementation plan

## Summary

Build Mona's Project Pulse as a small, dependency-free static dashboard that helps contributors scan active projects, owners, status, recent activity, priority or risk, and a concise project summary. Follow the project brief in `.github/project-pulse-brief.md` and the exercise requirements in `.github/steps/3-step.md`. The app should open as a dashboard at `index.html`, with project content loaded from JSON and served over HTTP by the VS Code launch configuration.

There is no existing application, framework, package manifest, or front-end test runner in this repository. Keep the implementation consistent with the exercise's lightweight static-app scope; use browser APIs and existing Python/VS Code support rather than adding dependencies.

## Responsibilities and file assignments

| Owner | Assignment | Responsibilities |
| --- | --- | --- |
| **Designer** | `app/styles.css` | Define the visual system, responsive layout, information hierarchy, accessible color/contrast and focus treatment, and polished project-card/status/priority styling. Provide stable `.dashboard` and `.project-card` hooks and coordinate any additional class or markup assumptions with Coder before implementation. |
| **Coder** | `app/project-data.json` | Create a valid top-level `projects` array. Include `name`, `owner`, `status`, `recentActivity`, and `priority` for each example project; also include a concise `summary` to meet the contributor-friendly summary requirement. Use representative, clearly editable sample entries. |
| **Coder** | `.vscode/launch.json` | Add strict JSON for the **Run Project Pulse Dashboard** configuration. Run `python3 -m http.server 5500` with `cwd` set to `${workspaceFolder}/app`; configure `serverReadyAction` to open `http://localhost:%s/index.html`, not the app directory root. |
| **Coder** | `app/index.html` | Create semantic, accessible dashboard markup with the exact page title “Project Pulse”; reference `styles.css` and `project-data.json`; render each project as a `.project-card` showing all required data and its summary. Include a useful loading, empty, and data-load error state. |
| **Orchestrator** | No application files | Sequence the assignments, share the data and CSS/markup contracts, resolve conflicts, and coordinate final integration and validation. |
| **Planner** | `docs/project-pulse-plan.md` | Document phases, ownership, dependencies, parallel work, risks, and validation; do not implement the application. |

Designer and Coder must keep file ownership separate. Designer owns the stylesheet; Coder owns the HTML, JSON, and launch configuration. Coder should not edit the stylesheet unless the Orchestrator explicitly reassigns it.

## Ordered implementation steps

1. **Confirm shared contracts — Orchestrator, Planner, Designer, Coder.** Agree on the JSON shape (`projects` array with the five required fields plus `summary`), status and priority labels, semantic HTML structure, and CSS hooks. At minimum, HTML must use `.dashboard` and `.project-card`; Designer may define more hooks and communicate them before Coder integrates the markup. Keep these decisions aligned with the brief and exercise checks.
2. **Create independent foundations in parallel.**
   - **Designer:** implement `app/styles.css` using the agreed hooks. Establish a responsive card grid, readable spacing and typography, visible status badges, distinguishable priority/risk, and accessible focus and contrast states. Use rounded corners and shadows without making them the only means of conveying meaning.
   - **Coder:** create `app/project-data.json` with multiple realistic sample projects, and `.vscode/launch.json` with the specified server command, app working directory, launch name, and dashboard URL.
3. **Implement and connect the page — Coder.** After the data contract and Designer's selectors are known, create `app/index.html`, link the stylesheet, load `project-data.json` over the local HTTP server, and render project cards with name, owner, status, recent activity, priority, and summary. Handle loading, empty data, and fetch/parse failures visibly. Use text-safe DOM insertion for data rather than treating project content as trusted HTML.
4. **Integrate and validate — Orchestrator with Designer and Coder.** Review the four assigned files together, check that the page's actual markup matches the stylesheet hooks and data fields, exercise the launch configuration in the Codespace, and resolve issues before handoff.

## Dependencies and parallel work

- Step 1 is a prerequisite for implementation: agreeing on the project schema and CSS hooks prevents mismatched markup, styling, and data.
- In Step 2, the Designer's stylesheet and Coder's JSON and launch configuration can be produced **in parallel** because their file scopes do not overlap and the shared contract is established first.
- Step 3 is **sequential after Step 2**: the HTML depends on the agreed JSON shape and the completed CSS hooks. Coder can work on the page structure earlier only against the agreed contract, then must reconcile it with Designer's finished stylesheet.
- Step 4 is **sequential after all four files exist**. Browser-level checks depend on the complete integration and launch configuration.
- Keep any changes within the named file assignments; if a contract change becomes necessary, Orchestrator coordinates it before both agents proceed.

## Edge cases and risks

- Missing, malformed, or unavailable JSON should produce a readable error rather than a blank dashboard; an empty `projects` array should have a distinct empty-state message.
- Long project names, summaries, or recent-activity text must wrap without breaking the card grid or causing horizontal scrolling.
- Unknown, inconsistent, or absent status/priority values should remain legible and must not rely on color alone. Avoid assuming a fixed set of labels unless it is agreed in Step 1.
- Ensure cards and controls remain usable at narrow viewport widths, at high zoom, with keyboard navigation, and with assistive technology; preserve adequate contrast and visible focus.
- `fetch()` cannot reliably load the JSON when the page is opened directly as a `file://` URL. Test through the provided local HTTP launch configuration so `index.html` and `project-data.json` share the `app/` origin.
- Port 5500 may already be occupied, Python may be unavailable in another environment, or VS Code may not launch the browser as expected. Test in the target Codespace and report any environment-specific limitation rather than silently changing the required command or URL.
- Keep `.vscode/launch.json` valid strict JSON (no comments or trailing commas), with `cwd` pointing to `app/` and a URL ending in `/index.html`; otherwise the server may show a directory listing instead of Project Pulse.
- Sample project names, labels, and activity are not supplied in the brief. Make sample content obviously illustrative and easy for Mona's team to replace.

## Validation expectations

1. Confirm all four assigned files exist and inspect the integrated result for the exact **Project Pulse** title, references to `styles.css` and `project-data.json`, `.dashboard` and `.project-card` hooks, and visible name, owner, status, recent activity, priority, and summary.
2. Parse both JSON files with `python3 -m json.tool app/project-data.json` and `python3 -m json.tool .vscode/launch.json`. Verify `projects` is an array and each entry has the required fields.
3. Check that the stylesheet includes `.dashboard`, `.project-card`, responsive behavior, `border-radius`, and `box-shadow`, and manually inspect contrast, focus visibility, semantic hierarchy, narrow-screen behavior, and long-text wrapping.
4. In VS Code Run and Debug, select **Run Project Pulse Dashboard** and verify it starts `python3 -m http.server 5500` from `${workspaceFolder}/app`, opens `http://localhost:5500/index.html` (through the `%s` URL pattern), displays project cards rather than a directory listing, and successfully loads the JSON. Stop the server after the check.
5. In the browser, verify the populated view and, where practical, the empty and failed-load states. Confirm text is rendered safely and the dashboard remains usable with keyboard navigation and a narrow viewport.
6. Confirm the plan satisfies the Step 2 workflow expectations: `docs/project-pulse-plan.md` exists and names Project Pulse, Designer, Coder, all four assigned paths, dependencies, parallel work, and validation. The Step 3 workflow checks the application files, required content/hooks, and JSON syntax; successful workflow checks complement, but do not replace, the manual launch and accessibility review.

## Open questions

- The brief does not provide Mona's real project names, project summaries, status/priority vocabulary, or brand palette. Use editable illustrative data and a restrained neutral visual system unless Mona or the Orchestrator supplies those details.
- Confirm during implementation that the target Codespace's VS Code setup honors `serverReadyAction` with the chosen Python launch command and can open the browser externally. The required command, port, app working directory, and `index.html` target are specified in the exercise; only environment behavior remains uncertain.
