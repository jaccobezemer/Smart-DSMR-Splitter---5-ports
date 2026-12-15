# Smart DSMR P1 Splitter - 5 ports

Device that splits the P1 port into four individually functioning P1 ports (P2, P3, P4 and P5).
It will let four devices communicate with the DSMR P1 port at different intervals.
In my case I use this device to connect a HomeWizard P1 meter, an Alfen EV Charger load balancer and a Sessy Meter for a Sessy Battery. P5 is available for one more device.

Each output port has its own data request line and its own blue LED that lights up while that port requests data. The green LED lights up when a telegram is received from the meter.

## Schematics

![Schema](/media/Schematic_Smart_DSMR_Splitter_v3.0.svg?raw=true "Schema")

+ [KiCad project](/hardware/kicad/ "KiCad project") (schematic, PCB and JLCPCB manufacturing files for v3.0)

## PCB images

![PCB top](/media/PCB_top_view.png?raw=true "PCB top")

![PCB bottom](/media/PCB_bottom_view.png?raw=true "PCB bottom")

## Previous version

Version 2.2 of the board had four ports (P1 in, P2 to P4 out) and was designed in EasyEDA. Those design files are kept for reference:

+ [EasyEda Schematic v2.2](/hardware/schematics/SCH_Active-P1-DSMR-Switch_2025-04-20.json? "EasyEda Schematic")

+ [EasyEda PCB v2.2](/hardware/pcb/PCB_PCB_Smart-DSMR-Splitter_2025-04-20.json? "EasyEda PCB")

## Libraries Used

+ [Arduino Dutch Smart meter (DSMR) parser](https://github.com/matthijskooijman/arduino-dsmr) (slightly modified)

## License

All of the code in this project is licensed under the GNU General Public License v3.0 (GNU GPLv3) license.
