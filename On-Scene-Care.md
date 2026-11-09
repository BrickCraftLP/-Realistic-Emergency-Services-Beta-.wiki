# On-Scene Care

## Vanilla behaviour

Patients board instantly. There is no treatment on scene and no doctor.

## On-scene care time

The crew stays with the patient for a **configurable number of game minutes** before the patient boards.

- **Driving time does not count**; the timer runs only while the crew is on scene.
- With an **NEF** involved, care starts when **both** crews are there.
- If the NEF does not arrive within the **maximum wait**, the ambulance crew starts care alone.

*Implementation:* `OnSceneCareSystem` and `CrewHoldSystem` clear the ambulance's `AtTarget` flag so the patient does not board yet. See [Architecture](Architecture).

## Scene parking

Vehicles park off the road instead of blocking traffic. Placement preference:

1. A free **parking spot** (preferred over the sidewalk)
2. The **sidewalk**
3. **Parking lanes**
4. **Intersection corners**

**Angled parking** keeps the rear of the vehicle out of the lane.

## Related

- [Calls and Crews](Calls-and-Crews) for NEF dispatch
- [Settings](Settings) for care time and wait options
