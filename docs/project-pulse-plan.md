# Project Pulse Dashboard Implementation Plan

## Summary

Build a small static Project Pulse dashboard that helps Mona's contributors quickly
understand active projects, owners, status, recent activity, and priority. The
implementation uses the existing custom-agent roles: the Orchestrator coordinates,
the Planner defines the approach, the Designer owns visual and accessibility
decisions, and the Coder implements the assigned files.

## Ordered implementation steps

1. Establish the dashboard structure and data contract.
   - Coder creates `app/project-data.json` with a top-level `projects` array.
   - Each object includes `name`, `owner`, `status`, `recentActivity`, and `priority`.
   - Coder should validate the JSON before later UI work depends on it.

2. Define the page structure and markup.
   - Coder creates `app/index.html`.
   - Use the exact page title `Project Pulse`.
   - Link `styles.css` and reference or load `project-data.json`.
   - Include an accessible dashboard container and a project-card rendering path.
   - Each rendered card uses the `project-card` class and displays status,
     `recentActivity`, and priority.

3. Define the visual system and responsive layout.
   - Designer leads layout, information hierarchy, badges, spacing, typography,
     responsive behavior, and accessibility.
   - Coder creates `app/styles.css` from the Designer decisions.
   - Include `.dashboard` and `.project-card`.
   - Use visible cards, border radii, shadows, clear status treatments, readable
     contrast, and a responsive layout that remains usable at narrow widths.

4. Add runnable preview configuration.
   - Coder creates `.vscode/launch.json` as strict JSON with no comments.
   - Add the `Run Project Pulse Dashboard` launch configuration.
   - Set `cwd` to `${workspaceFolder}/app`.
   - Run `python3 -m http.server 5500`.
   - Configure `serverReadyAction` to open
     `http://localhost:%s/index.html`, so VS Code opens the dashboard frontend
     rather than an app directory listing.

5. Integrate and validate the result.
   - The Orchestrator confirms that markup, styles, data, and launch configuration
     agree on file names and rendered fields.
   - Coder performs syntax and browser-facing checks.
   - Designer verifies visual hierarchy and responsive/accessibility behavior.

## File assignments

- `app/project-data.json`
  - Owner: Coder.
  - Responsibility: provide the top-level `projects` array and project fields.
  - This file is the source of truth for card content.

- `app/index.html`
  - Owner: Coder.
  - Responsibility: provide the dashboard semantics, title, stylesheet reference,
    data reference, card rendering, and visible project values.
  - Designer provides markup guidance for hierarchy and accessibility, while Coder
    owns the final file.

- `app/styles.css`
  - Owner: Coder.
  - Responsibility: implement the Designer-approved visual system and responsive
    layout.
  - Designer owns visual/accessibility decisions and the `.dashboard` and
    `.project-card` selector patterns.

- `.vscode/launch.json`
  - Owner: Coder.
  - Responsibility: add the strict-JSON launch configuration that serves `app/`
    and opens `index.html`.

## Designer responsibilities

- Translate the brief into a polished, contributor-friendly dashboard.
- Establish the card hierarchy, status badge treatment, priority/risk emphasis,
  typography, spacing, and responsive layout.
- Specify accessible markup and labels, keyboard behavior, readable contrast,
  focus behavior, and reduced motion where applicable.
- Review card data presentation so project name, owner, status, recent activity,
  and priority are easy to scan.
- Report design decisions and validation recommendations to the Orchestrator.

## Coder responsibilities

- Implement the static app and launch configuration within the assigned files.
- Keep the JSON contract explicit and deterministic.
- Render project cards using the `project-card` class.
- Use simple, predictable JavaScript or static markup appropriate to the data.
- Keep markup and styles consistent with the Designer's decisions.
- Validate JSON and configuration syntax and report remaining risks.

## Dependencies

- `app/project-data.json` should exist and parse before card rendering is verified.
- `app/index.html` depends on `app/styles.css` and `app/project-data.json`.
- `app/styles.css` depends on the settled card structure and deterministic class
  names, especially `.dashboard` and `.project-card`.
- `.vscode/launch.json` depends on the final app location and `app/index.html`;
  it must serve from `app/`.
- Browser and launch validation depends on all implementation files being present.

## Parallel work decisions

### Can run in parallel

- The Designer and Coder can agree on the card structure while the Designer
  specifies visual states and the Coder prepares the data and launch configuration.
- `.vscode/launch.json` can be created after the app directory contract is known,
  and can proceed while final styling is being completed.
- JSON fixture creation can proceed independently after the field names are fixed.

### Must run sequentially

- Final `app/index.html` card markup should follow the agreed data contract.
- `app/styles.css` finalization should follow approval of the card structure and
  Designer hooks.
- Browser validation must wait until index, styles, data, and launch configuration
  are all present.
- Launch configuration validation must wait until `app/index.html` exists and
  the launch URL/working directory are final.

## Edge cases and risks

- Status and priority values may vary in length or capitalization. Add neutral
  fallbacks and consistent badge styling instead of depending on exact strings.
- Missing or malformed project data must fail visibly enough for contributors to
  diagnose it without breaking the whole page.
- The dashboard should remain readable at narrow widths and avoid horizontal
  overflow.
- Use semantic headings and labels; do not rely on color alone for status.
- The server must open `index.html`, not a directory listing.
- Keep the launch JSON comment-free and valid for VS Code.

## Validation expectations

The implementation is complete when:

- `app/index.html` exists and contains the exact title `Project Pulse`.
- `app/index.html` links `styles.css` and references or loads `project-data.json`.
- `app/index.html` renders visible cards with the `project-card` class and shows
  status, `recentActivity`, and priority.
- `app/styles.css` exists and includes `.dashboard`, `.project-card`,
  `border-radius`, `box-shadow`, and responsive layout rules.
- `app/project-data.json` parses successfully and has a top-level `projects`
  array; every project includes `name`, `owner`, `status`, `recentActivity`,
  and `priority`.
- `.vscode/launch.json` parses as strict JSON and names the configuration
  `Run Project Pulse Dashboard`.
- The launch configuration uses `${workspaceFolder}/app` or an equivalent app
  working directory, runs `python3 -m http.server 5500`, and opens
  `http://localhost:%s/index.html`.
- Running the configuration opens the dashboard frontend, not a directory listing.
- Visual review confirms readable spacing, clear hierarchy, visible status and
  priority treatments, responsive behavior, and accessible contrast/semantics.

## Open questions

- No external framework or build system is required because the brief specifies a
  small static app.
- Project count and final sample project names can follow the Coder and
  Designer's deterministic fixture choices unless Mona provides stricter data.
