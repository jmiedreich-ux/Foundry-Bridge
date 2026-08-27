# Current handoff

## Established

- Foundry Bridge is separate from the Foundry control-library repository.
- Its purpose is mechanical migration: inspect a running UI, produce a neutral inventory, map high-confidence source patterns to Foundry controls, and validate the result.
- It preserves product copy, behavior, data bindings, IDs, names, existing classes, and styling unless an approved mapping explicitly says otherwise.
- It does not choose a new skin, layout, visual design, product workflow, or control semantics when those are ambiguous.
- Native controls and explicit accessibility/form relationships are high-confidence discovery candidates; arbitrary interactive containers are review-only until an approved mapping exists.
- The browser inventory and source codemod are separate stages. Browser evidence describes actual rendered behavior; source mapping makes a bounded change only when it can be tied to that evidence.

## Exact next action

Create the first feature record: browser inventory capture and confidence-report format. Do not implement a converter before that record is approved.

