# Foundry Bridge charter

## Purpose

Foundry Bridge makes adoption of Foundry controls safer and less repetitive. It identifies existing rendered controls and their observable behavior, then performs only high-confidence, mechanical source conversion to Foundry controls.

The tool does not decide what a product should look like or how a user journey should work. It preserves the existing product while replacing approved display/control primitives.

## In scope

- Browser inventory of rendered native controls and explicit accessibility relationships.
- Capture of roles, accessible names, labels, descriptions, required/disabled/read-only state, form ownership, IDs, names, focusability, and observed interaction outcomes.
- A neutral inventory report that names each candidate, its confidence, evidence, proposed Foundry mapping, source location when known, and preserved properties.
- AST-based codemods for approved, high-confidence mappings.
- Preservation of data binding, event handlers, form names, IDs, validation connections, tests, and existing CSS classes/styles unless a mapping explicitly documents a necessary change.
- Before/after validation through TypeScript, existing product tests, and DOM/accessibility comparison against a running target.

## Out of scope

- New skins, visual design, layout rewrites, copy changes, or CSS redesign.
- Guessing whether an ambiguous custom interactive element is a Button, Tab, MenuItem, Dialog trigger, or another control.
- Replacing business logic, validation rules, remote data behavior, routing, or product workflow.
- Automatic conversion of low-confidence findings.
- A Foundry runtime, component library, or a dependency on a particular source framework in the first planning stage.

## Intended workflow

```text
Running application
  -> browser inventory
  -> confidence and evidence report
  -> approved mapping contract
  -> source locator
  -> bounded AST codemod
  -> existing tests + DOM/accessibility comparison
  -> review report
```

### Browser inventory

The inventory behaves like a purpose-built DevTools panel or automated browser capture. It records what the page actually renders and does, not what the source appears to intend.

High-confidence examples include a native `button`, labelled text input, `select`, checkbox, radio group, and explicit error/help association. A clickable `div`, a custom popup, or a collection of ARIA attributes with uncertain behavior is reported as ambiguous.

Example record:

```json
{
  "selector": "#account-form input[name=email]",
  "observed": "native text input",
  "evidence": {
    "role": "textbox",
    "accessibleName": "Email address",
    "required": true,
    "describedBy": ["email-help", "email-error"],
    "form": "account-form"
  },
  "candidate": "Field + TextField",
  "confidence": "high",
  "preserve": ["name", "id", "value binding", "change handler", "native reset", "existing classes"]
}
```

### Conversion safety

Each mapping contract defines:

- Eligible source and rendered patterns.
- Exact Foundry output and import changes.
- Properties and handlers preserved verbatim.
- Explicit refusals and ambiguous patterns.
- Before/after browser assertions and source/test commands.

The converter does not modify an inventory item unless the evidence and source location resolve to one approved mapping. It emits an actionable report for every skipped or ambiguous candidate.

## First vertical slice

Plan and prove one reversible mapping before broad implementation:

1. Capture a static browser inventory from a small React fixture containing native Button, Field/TextField, Checkbox, and Select patterns.
2. Emit a stable JSON report with evidence, confidence, and source-location placeholders.
3. Approve one mapping only: native labelled text input plus its existing label/help/error structure to Foundry `Field` and `TextField`.
4. Run a bounded codemod against the fixture.
5. Compare accessible name, form participation, required/disabled state, error/help relationship, and native reset before and after.

No mapping beyond that vertical slice is implied.

## Open decisions

- Browser capture host: DevTools extension, Playwright/CLI capture, or both.
- Initial source targets: React/TSX only, or a framework-neutral adapter model.
- Source-location strategy connecting runtime DOM evidence to source code.
- Report schema versioning and how user-reviewed exceptions are stored.
- Validation comparison format and tolerance for intentional Foundry markup differences.

