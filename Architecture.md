# Architecture

Realistic EMS **does not patch vanilla Burst jobs**. It adds ECS systems that run right after the vanilla ones and change flags vanilla already understands. This keeps the mod compatible with game updates and makes each feature independent.

## Approach per feature

| Goal | Approach | Systems |
|---|---|---|
| Depot-only dispatch | Clear `HasAvailableAmbulances` on hospitals; mark returning ambulances `Disabled` so vanilla will not dispatch them | `DepotOnlyDispatchSystem`, `AmbulanceReturnSystem` |
| Skip full hospitals | Clear a hospital's `CanCure*` flags after vanilla recomputes them, so pathfinding never targets it | `HospitalSelectionSystem` |
| On-scene care | Clear the ambulance's `AtTarget` flag so patients do not board yet | `OnSceneCareSystem`, `CrewHoldSystem` |
| Emergency driving | Set vanilla's blocker, lane-change and ignore-blocker flags each frame | `EmergencyLaneSystem`, `SignalOverrideSystem` |

## Project layout

- `RealisticEMS/`: the mod (C#, .NET Framework 4.8 target)
- `RealisticEMS/Setting.cs`: options and localisation
- `RealisticEMS/UI`: the in-game UI (Node toolchain)
- `Data/einsatzcodes.csv`: Vienna call-code list

## Design notes

- **Run after vanilla:** each system overrides vanilla's result for the frame instead of replacing vanilla logic.
- **Per-feature toggles:** a disabled feature simply does not run its system.
- **Safe fallbacks:** when no hospital qualifies, vanilla ranking applies so patients are never stranded.
