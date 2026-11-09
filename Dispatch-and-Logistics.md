# Dispatch and Logistics

This page covers who sends ambulances, when they are available, and where patients are taken.

## Vanilla behaviour

- Every hospital dispatches its own ambulances.
- A returning ambulance can immediately accept a new call, wherever it is.
- Patients are routed by travel cost; a full hospital only receives a small penalty.
- Vanila hospitals have a dipropionate amount of free Beds (Currently only vanilla capacities changed based on percentage. Custom capacities soon )

## Ambulance Depot

A new station type with **no beds** that houses many ambulances. The number of ambulances per depot is configurable.

- Once at least one depot exists, **hospitals stop dispatching ambulances**. Hospitals keep treating patients and (for some codes) send emergency doctor cars, see [Calls and Crews](Calls-and-Crews).
- This mirrors the real Vienna system, where ambulances are stationed at dedicated bases instead of hospitals.

## Depot-only availability

An ambulance that is returning from a call does **not** accept new calls until it is back at its depot. This avoids the vanilla effect of an ambulance across town instantly grabbing a call.

*Implementation:* `DepotOnlyDispatchSystem` clears `HasAvailableAmbulances` on hospitals, and `AmbulanceReturnSystem` marks returning ambulances `Disabled` so vanilla will not dispatch them. See [Architecture](Architecture).

## Bed-aware transport

Ambulances only drive to hospitals that:

1. have a free bed, and
2. can treat the patient.

If **no** hospital qualifies, vanilla ranking is used as a fallback, so patients are never stranded.

*Implementation:* `HospitalSelectionSystem` clears a hospital's `CanCure*` flags after vanilla recomputes them, so pathfinding never targets a full hospital.

## Bed capacity

- Hospital bed counts can be scaled by a percentage. Use this to make hospitals fill up more (or less) readily, which in turn exercises the bed-aware transport logic.

- If no beds are available within the city ambulances may drive to neighbouring cities to drop off patients (Toggle coming in future updates) 

## Tips

- Place depots near dense areas rather than next to hospitals; response time is driven by distance from the depot.
- Having more than one depot spreads coverage and keeps returning ambulances from clustering.
