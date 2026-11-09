# Settings

All options are in the in-game mod settings. They are defined in [`RealisticEMS/Setting.cs`](https://github.com/BrickCraftLP/Realistic-EMS-CS2/blob/main/RealisticEMS/Setting.cs). **German and English** are included.

## Option groups

| Group | Typical options |
|---|---|
| Dispatch and logistics | Depot-only availability, bed-aware transport, bed capacity (%), ambulances per depot |
| Calls and crews | Call codes, callsigns, NEF dispatch, police and fire support |
| On scene | Care time (game minutes), NEF maximum wait, scene parking |
| Emergency driving | Each driving aid, number of cars cleared per signal, drive-through delay |
| Diagnostics | **Debug logging** |

> Exact option names and default values are defined in `Setting.cs`. Check that file (or the in-game options) for the authoritative list.

## Debug logging

Turn this on before reproducing a bug. The log is written to `Logs/RealisticEMS.log`. See [Troubleshooting](Troubleshooting).
