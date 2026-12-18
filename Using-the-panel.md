# Using the front panel

**On starts the heater. Up and Down select heat from 1 to 8. Off begins cooldown.** The power buttons are on the left, the arrows on the right and the eight lights in between.

![MaxFire control panel on serial 5215, with On above Off and Up above Down](https://raw.githubusercontent.com/OpenMaxFire/OpenMaxFire/main/preservation/original/photos/front-control-panel.jpg)

## Reading the lights

| Model 115, manual Rev. A | What it means |
| --- | --- |
| Steady heat display | Your selected level. The fire can take time to reach it. |
| Heat lights blink slowly together while the thermostat is satisfied | The stove maintains the burn at level 1 and remembers your selection. |
| A particular number or combination keeps flashing | Record the pattern before resetting. Use the [fault chart](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Fault-lights). |

**Example.** You choose 6. When the room is warm enough, the thermostat stops calling for heat. The stove can run at 1 while the display still shows your blinking selection of 6. When demand returns it works back toward 6.

The thermostat described in Rev. A cannot start a cold stove. Bixby specifies an unpowered on/off thermostat and warns against a powered one. Later [format 07 settings](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Data-formats) can affect thermostat behavior. Check the actual configuration before assuming any restart behavior.

## Before starting

- Use clean, dry, whole shelled corn, premium wood pellets for room heaters or approved pelletized biomass. Bixby recommends corn at about 14% moisture or less. Avoid cracked or seed corn. Never burn garbage or use flammable liquids.
- **CORN is Fuel A. WOOD is Fuel B.** The separate fuel switch selects the settings for the fuel. The arrows only change heat. Bixby shipped the 115 set for corn. Have the switch checked with the stove cold and unplugged if its position is uncertain.
- Verify the fuel deflector is in place, the hopper lid is closed, the firebox door and ash drawer are latched, and all covers are fitted. Keep hands clear of the feeder.

See the [normal startup and shutdown timeline](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Normal-cycle) or [panel and harness photos](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Panel-and-harnesses).

## Sources

[Original panel photo](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/preservation/original/photos/front-control-panel.jpg) · [Model 115 manual, Rev. A, thermostat p. 7](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/preservation/original/manuals/7346103.pdf#page=9) · [Fuel and controls, pp. 21–23](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/preservation/original/manuals/7346103.pdf#page=23) · [Selected and current heat](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/docs/protocol/telemetry-fields.md) · [Firmware limits](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/docs/manuals/maxfire-owner-manual-2020866-rev-a.md)

---

[All guides](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Home)  /  **The MaxFire**  /  Previous • [Parts and airflow](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Inside-the-stove)  /  Next • [A normal cycle](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Normal-cycle)
