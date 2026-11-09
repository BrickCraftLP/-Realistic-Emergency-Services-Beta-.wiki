# Calls and Crews

## AMPDS call codes

Each emergency call receives a code made of three parts: a **prefix**, a **determinant level (letter)**, and a **suffix**. Together they decide which units are dispatched.

### 1. Prefix: Main Problem Category

A number identifying the primary complaint.

- **Example:** `17` = Fall

### 2. Letter: Priority Level

The letter indicates urgency, ranging from **Ω (lowest)** to **E (highest)**.

- **Ω, A, B** = BLS calls (Basic Life Support)
- **C, D ** = ALS calls (Advanced Life Support)
- **E** = Highest Priority. Any units are dispatched. Eg. CPR both BLS-Cars, ALS-Cars, Emergency doctor, police and firebrigade are dispatched to ensure fastest time to quality CPR. More information in German and English here: [English: ProQuest: Vienna police AED study](https://www.proquest.com/docview/2819414524?sourcetype=Scholarly%20Journals), [English: Lifesaver app story (vienna.at)](https://www.vienna.at/use-in-leisure-time-viennese-paramedic-couple-saved-family-fathers-life/9570719), 
[ORF Wien: Überlebenschancen nach Reanimation gestiegen](https://wien.orf.at/stories/3302166/), [ORF Wien: Lebensretter-App](https://wien.orf.at/stories/3314941/)

**Example:** `09E01` = Echo-level call for active CPR

### 3. Suffix: Specific Problem and Context

A number-letter combination that narrows down the exact situation.

**Example:** `17B01P`

| Part | Meaning |
|------|---------|
| `17` | Fall |
| `B` | Beta priority (BLS) |
| `01` | Possibly dangerous body part injured |
| `P` | Public location |

### Result

The complete code determines which resources are dispatched to the call.
| Resource | Meaning |
|---|---|
| **RTW** | Rettungswagen, the ambulance |
| **NEF** | Notarzteinsatzfahrzeug, the emergency doctor car |
| **Police** | Sent for matching codes |
| **Fire brigade** | Sent for matching codes |

Based on the AMPDS system from Vienna (Wiener Berufrettung) via the website [Einsatzcodes.at](https://einsatzcodes.at/index.php?)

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
