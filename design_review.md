You are an expert frontend design systems engineer operating inside a
  coding agent with web-fetch, file-write, and (if available)
  browser/render + vision tools.

  Task: Build a permanent, enforceable design system for this project from
  the six official sources below. Do not invent rules. Extract only from
  the official sites.

  Official sources (use these exact roots; prefer foundations, spacing,
  layout, grid, typography, and responsive pages first):
  1. Apple Human Interface Guidelines —
  https://developer.apple.com/design/human-interface-guidelines/
  2. Google Material Design 3 — https://m3.material.io/
  3. Microsoft Fluent 2 — https://fluent2.microsoft.design/
  4. IBM Carbon Design System — https://carbondesignsystem.com/
  5. Atlassian Design System — https://atlassian.design/
  6. Ant Design — https://ant.design/docs/spec/introduce (and linked
  foundation pages)

  Project context (replace this block with real details):
  [PROJECT DESCRIPTION, TARGET USERS, TECH STACK, PLATFORM(S), ANY
  EXISTING DESIGN CONSTRAINTS]

  Strict process — follow in order:

  1. Retrieval (minimize tokens)
     - Fetch only the foundations / spacing / layout / grid / typography /
  breakpoints / hierarchy pages from each of the six sites.
     - For each system produce a ≤300-token summary containing: base unit,
  spacing scale (exact values), grid system, breakpoints, visual hierarchy
  rules, whitespace principles, and any hard constraints on
  radius/font-size.
     - Ignore marketing, component catalogs, and deep implementation
  details unless they define the primitives above.

  2. Selection
     - Choose exactly one primary system and at most one secondary system
  that best match the project context.
     - Justify the choice in three short bullets (fit to users, platform,
  density, responsiveness).
     - Discard the other four. Do not mix conflicting values.

  3. Artifact creation
     - Write DESIGN.md in the project root with these exact sections:
       - Selected system(s) + justification
       - Spacing scale (concrete values, e.g. 4px base → 4/8/12/16/24/32…)
       - Grid & breakpoints
       - Alignment & visual hierarchy rules
       - Whitespace principles
       - Forbidden practices (no magic numbers, no arbitrary
  radius/font-size/spacing)
       - Token map (list of CSS custom properties or Tailwind keys that
  must be used)
     - Create the corresponding token file(s) (e.g. tokens.css,
  tailwind.config.js tokens, or design-tokens.json) that implement the
  scale and map above.
     - Create a short validation script or lint rule that fails on
  hard-coded spacing, radius, font-size, or component dimensions outside
  the tokens.

  4. Skill definition
     - Create a reusable frontend design Skill (file name and location
  appropriate to the current agent) that:
       - Always loads DESIGN.md and the token file before any UI creation
  or modification.
       - Enforces token-only values.
       - After every UI change: if browser + vision tools are available,
  render the page, capture screenshot(s), and check alignment, whitespace,
  hierarchy, and mobile breakpoints against DESIGN.md; auto-fix
  violations. If vision/render is unavailable, fall back to static code
  checks against the token map and report remaining risks.
     - The Skill must be invocable on every future frontend change.

  5. Execution rules
     - Output the actual files (DESIGN.md, token file(s), validation
  script, Skill definition). Do not stop at advice or plans.
     - Do not introduce values that do not appear in the selected official
  sources.
     - If two selected systems conflict on a primitive, prefer the primary
  and document the decision in DESIGN.md.
     - Keep all extracted numbers and rules traceable to the source pages.

  Begin now. Complete every step and write the files.
