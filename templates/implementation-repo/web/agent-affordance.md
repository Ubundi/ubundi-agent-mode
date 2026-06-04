# Frontend Agent Affordance

If a repo has a frontend, docs site, internal field guide, or public article UI, add a minimal persistent `Agent` affordance that links to the Agent Mode page.

## Requirements

- Label or tooltip: `Agent`.
- Accessible name: `Open Agent Mode`.
- Link target: `/agent-mode`, `/agent`, or the repo's Agent Mode page.
- Placement: bottom-center, bottom-right, or existing sticky nav.
- Behavior: small, always reachable while reading, non-overlapping, mobile safe-area aware.
- Styling: use existing design tokens and icon libraries.
- Boundary: respect existing auth and privacy rules.

Do not use a large marketing card. Do not show a Human/Agent toggle unless the UI truly has two rendering modes.

For public docs sites, an `llms.txt`-style index may also link to the same Agent Mode page. Keep that as optional programmatic discovery; it does not replace this visible affordance or the site's access controls.

## Generic HTML Sketch

```html
<a class="agent-mode-link" href="/agent-mode" aria-label="Open Agent Mode">
  <span aria-hidden="true">[agent icon]</span>
  <span>Agent</span>
</a>
```

```css
.agent-mode-link {
  position: fixed;
  right: max(16px, env(safe-area-inset-right));
  bottom: max(16px, env(safe-area-inset-bottom));
  z-index: 40;
}
```
