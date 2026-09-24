## PCB Manufacturers
"Turnkey" PCB manufacturers provide an end-to-end service that includes component procurement, fabrication, assembly, and testing. We have successfully ordered potentiostat devices from [Neuronic Works, Inc.](https://neuronicworks.com/) and [Blind Buried Circuits, Inc. ](https://blindburiedcircuits.com/) which are based in North America, but many other PCB manufacturers of varying geographic regions can be easily found by web search. Mass-market PCB manufacturers ([JLCPCB](https://jlcpcb.com/), [PCBWay](https://www.pcbway.com/), etc.) will usually carry a larger stock of electronic components so that part swaps on the board can be minimized. 

## Board Specifications
This information, in addition to the Gerber design files (located in the folder `pcb-design/`), will be required by the manufacturer prior to a quote assessment.
- 2 layers, FR4, 0.062" ±10%, ENIG (2 µ") surface finish, 1 oz outer copper
- Green LPI solder mask both sides, white silkscreen top only
- SMT top side only — 328 pads, 19.6 mil min pitch
- 306 holes across 10 drill sizes, smallest 9.8 mil; 7.8 mil min trace/space; tented vias
- IPC Class II, RoHS, electrical test yes, no impedance control
- Board 2.913" × 1.335", panelized 12-up on a 9.94" × 9.51" array, route-and-retain

## Board Components
As mentioned above, mass-market PCB manufacturers should carry a large variety of electronic components in stock. However, if substitutions are required, consult the manufacturer to ensure the compatibility of the swapped component.

For example, the power supply (item PS1 in the bill of materials) can be successfully swapped from the [PDME1-S5-D5-S](https://mou.sr/4y708l8) (Cui Inc.) to a [DPU01L-05](https://mou.sr/4yWHQDb) (Mean Well Inc.), as the PDME1-S5-D5-S product life cycle has waned and may be out of stock.