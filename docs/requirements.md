# Vehicle Requirements

Status: Initial draft  
Owner review required before Gate 0A

Use **Must**, **Should**, and **Could** deliberately. A failed Must requirement
blocks the relevant gate unless a decision record changes it.

## Safety and Legal

- **Must:** be legally titleable and registrable in the owner's jurisdiction.
- **Must:** retain structurally sound occupant protection and seat-belt mounts.
- **Must:** retain functional service brakes, parking brake, exterior lighting,
  wipers, horn, and defrost.
- **Must:** use appropriately protected and routed fuel and electrical systems.
- **Should:** retain factory ABS and airbags with valid self-tests.
- **Open:** traction-control requirement and acceptable implementation.

## Reliability and Thermal Performance

- **Must:** hot restart reliably after heat soak.
- **Must:** maintain acceptable coolant and transmission temperatures in traffic
  with air conditioning operating.
- **Must:** avoid fuel, oil, coolant, exhaust, and transmission-fluid leaks.
- **Must:** expose meaningful diagnostic information through an accessible OBD
  connector or documented service interface.
- **Should:** tolerate sustained highway operation and ordinary summer traffic.
- **Open:** quantitative ambient-temperature, grade, load, and duration targets.

## Drivability

- **Must:** provide predictable throttle response, idle, gear engagement, and
  braking.
- **Must:** provide functioning brake-shift interlock and reverse lamps.
- **Should:** provide factory-like cold start, idle quality, shift behavior, and
  cruise control.
- **Should:** avoid unnecessary wheelspin or harsh low-speed behavior.
- **Open:** performance targets and rear-axle ratio.

## Comfort and NVH

- **Must:** retain functional heating, ventilation, air conditioning, and
  windshield defrost.
- **Must:** avoid exhaust intrusion into the cabin.
- **Should:** avoid sustained exhaust drone at planned highway speeds.
- **Should:** preserve comfortable ride, seating position, and steering effort.
- **Open:** measurable cabin sound target and reference test method.

## Integration

- **Must:** provide accurate road speed, engine speed, coolant warning, fuel
  level, charging status, oil-pressure warning, and malfunction indication.
- **Must:** retain exterior lighting and body functions independent of
  powertrain behavior.
- **Must:** document every non-factory circuit, splice, connector, fuse, relay,
  module, and calibration dependency.
- **Should:** use the original instrument presentation where feasible.
- **Should:** have no unexplained warning lamps during normal operation.
- **Open:** cluster, PATS/security, CAN gateway, and torque-management strategy.

## Serviceability

- **Must:** permit routine oil, filter, belt, plug, fluid, and brake service
  without removing the engine or body structure.
- **Must:** use documented, replaceable service parts wherever practical.
- **Must:** label both sides of every added harness connector.
- **Should:** minimize one-off wear parts and stranded-vehicle dependencies.
- **Should:** retain access to transmission fill/level service and major grounds.

## Appearance

- **Should:** look cohesive, restrained, and plausibly production engineered.
- **Should:** preserve the Thunderbird's exterior and interior character.
- **Could:** conceal modern controls where doing so does not harm serviceability.

## Owner Inputs Needed

- registration/emissions jurisdiction
- initial chassis budget and total-project planning range
- clean-title requirement
- acceptable rust, paint, interior, and mechanical condition
- preferred colors and disallowed colors
- hardtop requirement
- intended annual mileage, trip length, weather, and fuel grade
- desired acceleration/power behavior and tolerance for tire spin

