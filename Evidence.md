# How much can I trust a result?

**Look for the exact board, program version and observation behind a claim.** “The motor was commanded on,” “the motor turned” and “the controller saw feedback” describe three different events.

[Browse the testing record](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Test-results) · [Check a saved test result](https://github.com/OpenMaxFire/OpenMaxFire/blob/19ba98e30a8f201a9bca65531418baab6042dd1f/docs/research-record/test-records.md)

| Evidence | What it can establish | What it leaves open |
| --- | --- | --- |
| Factory manual or release note | The manufacturer’s instructions for that model and revision | A later board or firmware can behave differently. |
| Photograph | A label, a connector or a visible cable route | Wiring behind a connector, polarity and electrical isolation. |
| Owner report | What someone observed on their equipment | Exact timing, missing steps or repeatability without raw evidence. |
| Program analysis | What a specific firmware or PC program encodes | Which conditions occurred on an actual stove. |
| Replay | What the software extracts from saved bytes | What happened outside the recording. |
| Simulation | How a tool handles controlled inputs | Physical timing, heating and mechanical behavior. |
| Instruction emulation | What the recovered PIC code did under a particular hardware model | Unmodeled sensors, brownouts and live output behavior. |
| Recorded hardware test | Measurements or captured traffic for one documented setup | A guarantee for other boards, versions or operating conditions. |

## Three examples

**The panel ribbon.** A 9067-0404 diagram and Figure 37 in the Model 115 manual show main J7 at the front panel. A 9067-0604 photograph shows the ribbon there. That is good evidence for [which connector to look for](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Panel-and-harnesses). It does not establish each contact’s function.

**A flashing light disappears in a log.** On 2.02 the captured lamp signal alternates with zero. An isolated zero during that blink cannot clear the diagnosis. Check a sequence in [telemetry](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Signals), and keep the numerical pattern.

**The chip verified.** A PICkit verification compares the contents selected by that operation. Independent before-and-after exports can also reveal changes outside the intended area. Neither result alone confirms that heat, airflow and safety controls operate correctly.

## Which record takes precedence?

For operation or service, use the correct factory manual and qualified service advice. For a software claim, follow the source links to the matching program or trace. Older investigation notes keep their historical context. If sources disagree, retain the disagreement and [report the missing evidence](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Contribute).

[Recorded bench history](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Bench-results) · [Simulator results](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Simulator-results) · [Research status](https://github.com/OpenMaxFire/OpenMaxFire/blob/19ba98e30a8f201a9bca65531418baab6042dd1f/docs/STATUS.md) · [Technical library](https://github.com/OpenMaxFire/OpenMaxFire/blob/19ba98e30a8f201a9bca65531418baab6042dd1f/docs/README.md)

---

[All guides](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Home)  /  **Research and records**  /  Previous • [Simulator results](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Simulator-results)  /  Next • [Manuals and downloads](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Archive)
