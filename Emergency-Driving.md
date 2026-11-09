# Emergency Driving

All driving aids apply **only to vehicles with lights on** (emergency response). Each aid has its own toggle.

## Overview

| Aid | What it does |
|---|---|
| Immediate blocker push | Pushes blocking vehicles right away instead of waiting 5 seconds |
| Lane change | Changes lanes around a blocked lane |
| Turn from any lane | Allows turning from any lane |
| Signal override | Holds the signal green to clear a red light, up to a configurable number of cars |
| Emergency corridor | Traffic stops and moves to the edges; the ambulance passes between |
| Oncoming overtake | Passes slow traffic or trucks on the oncoming lane when it is free (fire engines too) |
| Drive-through | After N seconds still blocked, drives through the blocker as a last resort |
| Stuck guard | Prevents vanilla from deleting a briefly deadlocked ambulance |

## Details

### Signal override
The vehicle holds the traffic signal green to clear the junction. The number of cars it may clear is configurable. *Implementation:* `SignalOverrideSystem`.

### Emergency corridor
On multi-lane roads, traffic stops and moves toward the edges, leaving a corridor in the middle for the ambulance.

### Oncoming overtake
When the oncoming lane is free, the vehicle overtakes slow traffic or trucks on it. Fire engines use this too.

### Drive-through
A last resort: after the configured number of seconds still blocked, the vehicle drives through the blocker so it never stays stuck permanently.

### Stuck guard
Vanilla may delete an ambulance it considers stuck, **together with the patient**. The stuck guard prevents this for brief deadlocks. A **truly trapped** ambulance is still removed after about **2 minutes**.

### Pedestrian streets
Vehicles stop where they are with **no driving aids**.

## Implementation

`EmergencyLaneSystem` and `SignalOverrideSystem` set vanilla's own blocker, lane-change and ignore-blocker flags every frame. See [Architecture](Architecture).
