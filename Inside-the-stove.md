# What’s inside the stove?

**The MaxFire has two separate air paths.** One delivers heat to the room. The other supplies the fire and carries exhaust outdoors. Smoke at a room-air outlet or the hopper calls for [immediate attention](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Troubleshooting#smoke-or-overheating).

[Open the wide interior photo of stove 5215](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/preservation/original/photos/serial-5215-installed-controller/1000000400.jpg) · [See both boards together](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/preservation/original/photos/serial-5215-installed-controller/1000000399.jpg)

## Follow the fuel, air and ash

| Path | What happens in the Model 115 | If something seems wrong |
| --- | --- | --- |
| Fuel | The hopper stores fuel. The feeder wheel meters it down the tube toward the deflector and fire pot. | [Empty pot or light 8](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Starting-problems#the-pot-stays-empty) |
| Ignition | An air compressor and two igniters help light the fuel. The [auxiliary board](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Auxiliary-board) serves the igniters. | [Fuel arrives but won’t light](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Starting-problems#fuel-arrives-but-will-not-light) |
| Combustion | Air reaches the fuel through openings in the pot and lower paddle. The exhaust fan draws combustion gases through the stove and out the vent. | [Weak flame, smoke or light 6](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Unexpected-shutdown#airflow-and-the-exhaust-fan) |
| Room heat | The convection blower moves filtered room air past the heat exchanger and back into the room. Deposits on the tubes reduce heat transfer. | [Room filter and tube care](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Maintenance) |
| Ash | A motor drives the fire-pot mechanism to empty deposits into the drawer. Opening the drawer disables the dump. | [Jams or light 7](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Fault-lights#light-7) |

## What the controller watches

The [main board](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Main-board) receives the panel buttons, safety switches and sensor readings. The Model 115 manual shows **J10** for exhaust-fan speed and **J18** for exhaust temperature. The separate 9067-0404 drawing labels **J9** for feeder feedback. Its role on the photographed 9067-0604 remains uncertain. Check the [connector directory](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Connector-directory) for your board.

Use the photographs for identification. Keep the stove closed when running. Leave board, motor and powered wiring checks to a qualified technician.

## Sources

[Model 115 manual, printed pp. 24–31, figures 27–37](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/preservation/original/manuals/7346103.pdf#page=26) · [Installed photos on serial 5215](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/docs/hardware/installed-controller-photographs.md) · [Sensor and connector evidence](https://github.com/OpenMaxFire/OpenMaxFire/blob/main/docs/hardware/maxfire-motherboard-pinout.md)

---

[All guides](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Home)  /  **The MaxFire**  /  Previous • [Identify your model](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Identify-your-stove)  /  Next • [Panel controls](https://github.com/OpenMaxFire/OpenMaxFire/wiki/Using-the-panel)
