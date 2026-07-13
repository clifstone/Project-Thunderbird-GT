# Build Specification

Status: Concept baseline v0.2  
Phase: 0 - Definition and chassis acquisition

This file describes the current vehicle concept. Items marked **Target** are
requirements; items marked **Preferred** remain subject to an engineering gate.

## Vehicle

- **Target:** 2003-2005 Ford Thunderbird
- **Target:** structurally sound, legally transferable road vehicle
- **Target:** complete enough to baseline all retained body systems
- **Preferred:** clean title, unmodified wiring, complete interior, running and
  driving condition
- **Open:** model year, color, mileage ceiling, hardtop requirement

## Powertrain

- **Preferred:** complete matched 2013-2015 Camaro SS L99 6.2L and 6L80 dropout
- **Target:** naturally aspirated, quiet, conservative OEM-style calibration
- **Target:** functional air conditioning, cruise control, OBD diagnostics,
  reverse lamps, brake interlock, and coherent instrument behavior
- **Proposed:** mechanical AFM delete
- **Open:** retain or delete VVT
- **Open:** emissions and registration requirements
- **Gate:** do not purchase until dropout completeness criteria, legal path,
  preliminary packaging, and control architecture are documented

## Chassis and Driving Character

- **Target:** quiet grand-touring exhaust with no sustained cabin drone
- **Target:** predictable cooling in traffic with air conditioning operating
- **Target:** stable highway behavior and reasonable ride quality
- **Target:** retain ABS and airbags unless a later safety review establishes a
  documented, legal alternative
- **Open:** traction-control strategy
- **Open:** differential, ratio, half-shaft, and driveshaft strategy
- **Open:** brake and tire specification

## Integration

- **Target:** retain factory body, lighting, restraint, and convenience
  functions wherever practical
- **Target:** no unexplained warning indicators in normal operation
- **Target:** serviceable wiring with labeled connectors, documented splices,
  circuit protection, and diagnostic access
- **Open:** Ford cluster integration and CAN/data gateway architecture
- **Open:** Ford and GM module responsibilities

## Appearance

- **Target:** visually restrained OEM+ execution
- **Target:** no unnecessary exterior or interior changes
- **Open:** wheel, tire, exhaust outlet, and gauge presentation

## Global Constraints

- No irreversible chassis modification before fit is measured and documented.
- No major component is accepted solely because it is common in other LS swaps.
- Safety-critical fabrication and calibration require independent inspection or
  validation appropriate to the risk.

