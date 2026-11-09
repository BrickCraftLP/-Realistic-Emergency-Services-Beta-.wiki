# Calls and Crews

## AMPDS call codes

Each call receives an **Einsatzcode** from Vienna's code list, stored in `Data/einsatzcodes.csv` (source: Einsatzcodes Wien, einsatzcodes.at, as of 06.01.2025).

The code decides what is dispatched:

| Resource | Meaning |
|---|---|
| **RTW** | Rettungswagen, the ambulance |
| **NEF** | Notarzteinsatzfahrzeug, the emergency doctor car |
| **Police** | Sent for matching codes |
| **Fire brigade** | Sent for matching codes |

Based on the AMPDS system from Vienna (Wiener Berufrettung) via the website [Https://www.Einsatzcodes.at7](https://einsatzcodes.at/index.php?)

## Unit callsigns and live call status

Vehicles show a callsign, and the vehicle UI shows the live status of the call (for example en route, on scene, transporting).

## Emergency doctor cars (NEF) *(experimental)*

- Sent **from hospitals** for codes that list an NEF.
- Can also be **called in by the crew on scene** when they need a doctor.
- See [On-Scene Care](On-Scene-Care) for how care starts when an NEF is involved.

## Police and fire brigade support

Dispatched together with the ambulance for matching codes:

- Psychiatric calls
- AED / first-responder calls
- Locked doors

## Editing the code list

`Data/einsatzcodes.csv` is the data source for the code to resource mapping. Keep the file's existing column layout when editing it, and test changes in a throwaway save with **Debug logging** enabled.
