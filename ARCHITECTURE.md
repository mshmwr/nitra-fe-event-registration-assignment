# Nitra Event Registration — Architecture Overview

> Quick-start map for newcomers. For deep Vue ↔ React comparisons and per-section code walkthroughs, see [`guide.html`](./guide.html).

---

## 1. Component Tree

```mermaid
graph TD
    IP["IndexPage.vue\n📦 provideRegistration()"]
    SN["StepperNav\n(progress bar — receives props)"]
    RW["RegistrationWizard.vue\n📦 providePricing()"]
    S1["StepAttendeeInfo\nStep 1: Personal info + ticket"]
    S2["StepSessionSelection\nStep 2: Pick sessions"]
    S3["StepAddons\nStep 3: Workshops, food, merch"]
    S4["StepReviewSubmit\nStep 4: Review + submit"]
    OS["OrderSummary\n(sidebar price widget)"]

    IP --> SN
    IP --> RW
    RW --> S1
    RW --> S2
    RW --> S3
    RW --> S4
    RW --> OS
```

**Key roles:**
| Component | Role |
|---|---|
| `IndexPage` | Creates global state; drives top nav bar |
| `RegistrationWizard` | Stepper shell, handles submit, provides pricing |
| `StepperNav` | Progress bar; gets data via **props** (not inject) |
| Steps 1–4 | Pure UI — read/write shared state via inject |

---

## 2. Two Provide / Inject Channels

There are exactly **two** provide scopes. Every component that needs data injects from one or both.

```mermaid
flowchart LR
    subgraph CH1["Channel 1 — REGISTRATION_KEY (Symbol)\nprovided by IndexPage"]
        direction TB
        R1["state.attendee\n(name, email, phone…)"]
        R2["state.ticketType\n(general / vip / student)"]
        R3["state.selectedSessionIds"]
        R4["state.selectedAddons"]
        R5["state.currentStep\nstate.submitted\nstate.validationTriggered"]
    end

    subgraph CH2["Channel 2 — PRICING_KEY (Symbol)\nprovided by RegistrationWizard"]
        direction TB
        P1["ticketPrice (computed)"]
        P2["addonLineItems (computed)"]
        P3["vipWorkshopDiscount (computed)"]
        P4["addonsTotal / total (computed)"]
    end

    S1["StepAttendeeInfo"] -- "useRegistration()" --> CH1
    S2["StepSessionSelection"] -- "useRegistration()" --> CH1
    S3["StepAddons"] -- "useRegistration()\nusePricingInjected()" --> CH1
    S3 -- "usePricingInjected()" --> CH2
    S4["StepReviewSubmit"] -- "useRegistration()\nusePricingInjected()" --> CH1
    S4 -- "usePricingInjected()" --> CH2
    OS["OrderSummary"] -- "usePricingInjected()" --> CH2
```

> Steps mutate `state` directly (it's a `reactive` object). Because Vue's reactivity is reference-based, changes in any step are immediately visible everywhere else.

---

## 3. Composable Dependency Graph

Four composables; two dependency edges matter.

```mermaid
graph LR
    uReg["useRegistration / provideRegistration\n📦 raw reactive state"]
    uC["useConflicts\ndetects time overlaps"]
    uV["useValidation\nproduces per-step error maps"]
    uP["usePricing / providePricing\nticket + addon totals"]

    uReg -->|"selectedSessionIds\nselectedAddons"| uC
    uC -->|"conflictingSessionIds\nconflictingWorkshopIds"| uV
    uReg -->|"state (attendee, addons…)"| uV
    uReg -->|"ticketType, selectedAddons"| uP
```

**Dependency chain:**
```
useRegistration → useConflicts → useValidation
useRegistration → usePricing
```

`usePricing` is independent of conflicts and validation.
`useConflicts` never imports from validation.

---

## 4. Why useConflicts + useValidation Run Twice

Both `IndexPage` and `RegistrationWizard` call them independently. This is intentional:

```mermaid
sequenceDiagram
    participant IP as IndexPage
    participant RW as RegistrationWizard

    Note over IP: mount
    IP->>IP: provideRegistration() → state
    IP->>IP: useConflicts(state.selectedSessionIds, state.selectedAddons)
    IP->>IP: useValidation(state, conflictIds) → stepHasErrors
    IP-->>StepperNav: stepHasErrors (props) → red dot on nav tabs

    Note over RW: mount (child of IP)
    RW->>RW: useRegistration() → same state (injected)
    RW->>RW: useConflicts(...) → same conflict refs
    RW->>RW: useValidation(...) → step1Errors, step2Errors, step3Errors, isValid
    RW->>RW: providePricing(state.ticketType, state.selectedAddons)
    RW-->>Steps: passes error refs + submit handler
```

`IndexPage` only needs `stepHasErrors` to drive `StepperNav`.  
`RegistrationWizard` needs the full `stepXErrors` and `isValid` to run submit logic and show inline error messages.  
Both re-compute from the same reactive source, so they're always in sync.

---

## 5. Conflict Detection Flow

The hardest business logic: a session and a workshop can overlap in two different orders.

```mermaid
flowchart TD
    A["User selects session in Step 2\nor workshop in Step 3"]
    B["useConflicts recomputes\n(Vue computed — automatic)"]
    C{{"conflictingSessionIds\n(sessions that overlap each other)"}}
    D{{"conflictingWorkshopIds\n(workshops overlapping a session)"}}
    E["Step 2 UI: conflict badge\non session cards"]
    F["Step 3 UI: new workshop grayed out\nif it would overlap"]
    G["useValidation picks up both sets"]
    H{{"Submit pressed?"}}
    I["isValid = false\nstep2Errors / step3Errors populated\nvalidationTriggered = true"]
    J["API call → success screen"]

    A --> B
    B --> C & D
    C --> E
    D --> F
    C & D --> G
    G --> H
    H -->|"conflicts exist"| I
    H -->|"no conflicts"| J
```

**Edge case — 'already-selected' workshop:**  
A user can: select workshop (Step 3) → go back to Step 2 → add a conflicting session. Now the workshop is in the cart but can't be grayed out retroactively. `conflictingWorkshopIds` catches this and `step3Errors.workshopConflicts` blocks submit.

---

## 6. 4-Step User Flow

```mermaid
stateDiagram-v2
    [*] --> Step1 : page load
    Step1 --> Step2 : Next (no validation gate)
    Step2 --> Step3 : Next (no validation gate)
    Step2 --> Step1 : Back
    Step3 --> Step4 : Next (no validation gate)
    Step3 --> Step2 : Back
    Step4 --> Step4_err : Submit → isValid = false
    Step4_err --> StepX : auto-jump to first step with error
    Step4 --> Success : Submit → isValid = true
    Success --> [*]

    note right of Step1 : attendee info\nticket type
    note right of Step2 : session grid\nconflict badges shown live
    note right of Step3 : workshops / food / merch\nnew conflicts grayed out
    note right of Step4 : full-order review\nEdit links jump to any step
```

**Navigation rules:**
- Steps 1–3: "Next" advances freely — no per-step gate
- Submit (Step 4 only): triggers `validationTriggered = true`, runs all rules at once
- On failure: auto-navigates to the first step with errors

---

## 7. File Map (quick lookup)

```
src/
├── pages/
│   └── IndexPage.vue          ← Channel 1 provider + top layout
├── components/
│   ├── RegistrationWizard.vue ← Channel 2 provider + submit logic
│   ├── StepperNav.vue         ← progress bar (props-driven)
│   ├── OrderSummary.vue       ← injects pricing channel
│   ├── steps/
│   │   ├── StepAttendeeInfo.vue
│   │   ├── StepSessionSelection.vue
│   │   ├── StepAddons.vue
│   │   └── StepReviewSubmit.vue
│   └── ...                    ← shared UI atoms (FormField, SessionCard, etc.)
└── composables/
    ├── useRegistration.js     ← provideRegistration / useRegistration
    ├── useConflicts.js        ← time overlap detection
    ├── useValidation.js       ← per-step error maps
    └── usePricing.js          ← providePricing / usePricingInjected
```
