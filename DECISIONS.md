# Engineering Decisions

Use the format below for decisions that materially affect cost, safety,
packaging, interfaces, or the ability to reverse course.

Status values: Proposed, Accepted, Superseded, Rejected.

## Decision 0001 - Treat planning as a formal project phase

Status: Accepted  
Date: 2026-07-13

**Decision:** Complete a documented definition, acquisition, and feasibility
phase before beginning fabrication or purchasing the preferred dropout.

**Reason:** The project currently has neither a chassis nor a powertrain. Early
research and explicit gates can prevent buying incompatible or poor-condition
major components.

**Alternatives considered:** Buy the first suitable car and solve each problem
during fabrication.

**Consequences:** Progress will initially consist of requirements, candidate
screening, measurements, architecture, and risk reduction rather than visible
vehicle construction.

## Decision 0002 - Separate chassis and powertrain-donor records

Status: Accepted  
Date: 2026-07-13

**Decision:** Use `chassis/` for the Thunderbird and reserve `donor/` for the
Camaro donor or dropout.

**Reason:** Each has a different search, inspection, purchase, and provenance
workflow.

**Consequences:** A candidate ID must be unique within its respective folder.

## Decision 0003 - Preferred powertrain is not yet frozen

Status: Accepted  
Date: 2026-07-13

**Decision:** Treat the 2013-2015 Camaro SS L99/6L80 matched dropout as the
preferred architecture, subject to packaging, controls, legal, serviceability,
and budget gates.

**Reason:** A preferred direction focuses research without pretending that the
swap has already been proven in this chassis.

**Consequences:** No dropout purchase authorization exists yet. Research may
confirm the choice, change its scope, or produce a better-supported alternative.

## Decision Template

## Decision NNNN - Short title

Status: Proposed  
Date: YYYY-MM-DD

**Decision:**

**Reason:**

**Alternatives considered:**

**Consequences:**

**Evidence:**

