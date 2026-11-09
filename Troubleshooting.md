# Troubleshooting

## Reporting a bug

1. Enable **Debug logging** in the mod options.
2. Reproduce the problem.
3. Open an issue at https://github.com/BrickCraftLP/Realistic-EMS-CS2/issues
4. Attach `Logs/RealisticEMS.log`, and state your game version and mod version.

## Common situations

| Symptom | Explanation |
|---|---|
| Hospitals no longer send ambulances | Expected once an Ambulance Depot exists |
| Returning ambulance ignores a new call | Expected: ambulances take calls only from their depot |
| Ambulance drives to a hospital that seems far away | Bed-aware transport skips full hospitals or ones that cannot treat the patient |
| Patient does not board immediately | On-scene care time is running; driving time does not count |
| Ambulance removed after being stuck | A truly trapped ambulance is removed after about 2 minutes |
| No driving aids on a street | Pedestrian streets disable them; aids also need lights on |

## Isolating a problem

Every feature has its own toggle. Disable features one at a time to find which one causes the behaviour, and mention that in your report.

## Beta notice

Back up your saves before use.
