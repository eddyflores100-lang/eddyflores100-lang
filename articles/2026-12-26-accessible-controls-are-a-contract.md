# An accessible name belongs to the control, not its decoration

*26 December 2026 · AliceLabs LLC · Engineering notes*

A settings page can look perfectly clear while a screen reader, voice-control interface or semantic automation tool sees several indistinguishable controls. A label rendered next to a checkbox or slider does not necessarily name the interactive element. The useful contract is the accessible role, name, state and value of the element that actually receives focus.

## A concrete fix in Cboard

In [Cboard #2733](https://github.com/cboard-org/cboard/pull/2733), merged on 22 December, Edison Flores contributed a focused fix to the Scanning and Speech settings. Three checkboxes and five slider thumbs received translated accessible names; disabled controls stayed disabled. A non-interactive ElevenLabs connection indicator was made status feedback rather than an unnamed disabled button. Settings persistence was intentionally left unchanged.

This diagram is conceptual, not an application screenshot.

```mermaid
flowchart LR
    A["Visible translated label"] --> B["Focusable control"]
    B --> C["Accessible role + name + state"]
    C --> D["Keyboard, voice or assistive client"]
    E["Connection progress / result"] --> F["Non-interactive status"]
    F --> D
```

## Test the contract

Querying by role and accessible name is an effective regression check because changing the visual wrapper alone cannot satisfy it. For a slider, the name needs to be attached to the actual slider thumb. For a disabled setting, the name should still be present; changing its actionability is not the solution. A status message should not acquire a button role just because it originally came from a component styled like a button.

The PR describes 31 component tests passing three consecutive runs and a full Jest run of 118 suites and 1,291 tests. It also records Chromium accessibility-tree checks at widths of 1,280, 768 and 390 pixels, including keyboard behavior, disabled states and a local connection fixture. Those are the reported checks in the contribution, not a claim that all assistive technologies were tested.

## What remains to verify

Native apps, spoken output with a real screen reader, and connection to a real ElevenLabs account were outside the documented test scope. The W3C slider guidance also identifies touch-based assistive technology as a distinct compatibility consideration. Improving semantics and passing browser tests is valuable, but is not equivalent to a comprehensive accessibility audit.

For agent-facing interfaces the same principle is useful: the observable role and name should correspond to a real control, while a separate authority check decides whether an action is permitted. This is a design analogy, not a claim that Cboard integrates with AliceLabs products or that accessibility metadata grants permissions.

**Primary sources:** [Cboard merged PR #2733](https://github.com/cboard-org/cboard/pull/2733), [W3C ARIA APG slider pattern](https://www.w3.org/WAI/ARIA/apg/patterns/slider/), [W3C ARIA APG checkbox pattern](https://www.w3.org/WAI/ARIA/apg/patterns/checkbox/).

*Article prepared with AI assistance from the public contribution and documentation; claims are bounded to their evidence.*
