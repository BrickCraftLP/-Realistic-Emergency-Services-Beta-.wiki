# Realistic EMS (Beta)

**Realistic EMS** is a Cities: Skylines II code mod that reworks ambulances, modelled on Vienna's emergency medical service (*Wiener Rettung*). This wiki documents every feature, how it behaves in game, and how it is built.

> **Beta:** back up your saves. Report bugs in the [issue tracker](https://github.com/BrickCraftLP/Realistic-EMS-CS2/issues) and attach `Logs/RealisticEMS.log` (turn on **Debug logging** in the options first).

## Why this mod exists

Vanilla CS2 EMS is simple:

- Every hospital sends ambulances, and a returning ambulance can take a new call anywhere.
- Patients are routed by travel cost. A full hospital only gets a small penalty, so ambulances still drive to it.
- Patients board instantly: no care on scene, no doctor, no police or fire support.
- Ambulances get stuck in traffic, and vanilla may delete a "stuck" ambulance together with its patient.

Realistic EMS adds dedicated depots, coded calls, on-scene care and proper emergency driving. **Every feature has its own toggle.**

## Pages

| Page | Contents |
|---|---|
| [Installation](Installation) | Requirements, subscribing, first-time setup |
| [Dispatch and Logistics](Dispatch-and-Logistics) | Ambulance Depot, depot-only availability, bed-aware transport, bed capacity |
| [Calls and Crews](Calls-and-Crews) | AMPDS call codes, RTW/NEF, police and fire support, callsigns, call status |
| [On-Scene Care](On-Scene-Care) | Care time, NEF waiting, scene parking |
| [Emergency Driving](Emergency-Driving) | Blocker pushing, lanes, signals, corridor, overtake, drive-through, stuck guard |
| [Settings](Settings) | How the options are organised, languages |
| [Architecture](Architecture) | How the mod hooks into vanilla ECS systems |
| [Building from Source](Building-from-Source) | Toolchain and build command |
| [Troubleshooting](Troubleshooting) | Bug reports, logs, known limitations |
| [Glossary](Glossary) | RTW, NEF, AMPDS, Einsatzcode and other terms |

## Credits

Call codes: Einsatzcodes Wien (einsatzcodes.at), as of 06.01.2025.
