# Smiley LED PCB

My first PCB design! A smiley face board with LEDs that light up the outline, eyes, and mouth using the TLC5947 LED driver.

![Smiley PCB Render](images/Smiley_Render.jpg)
![Routed PCB](images/Routed_Smiley.png)

## Features

- Smiley face design with LED-lit features
- TLC5947 LED driver chip for individual LED control
- 12-bit PWM control per LED channel
- Chainable design (via serial data)

## Hardware

- **LED Driver**: TLC5947
- **Datasheet**: [TLC5947 on TI website](https://www.ti.com/product/TLC5947)

## Files

- `Smiley.kicad_pcb` - PCB layout
- `Smiley.kicad_sch` - Schematic
- `production/` - Production files (BOM, positions, netlist)
- `mfr/` - Gerber files for manufacturing

## Manufacturing

Gerber files and drill files are ready in the `mfr/` directory. BOM and position files are in `production/`.

**PCBWay Recommendation**: I highly recommend [PCBWay](https://www.pcbway.com/) for manufacturing. They offer great service, quick turnaround times, and are very helpful. I especially appreciate the human contact through their message center—they personally confirm placements and part selections with you, ensuring everything is perfect before production.

## License

Open source hardware - feel free to modify and share!
