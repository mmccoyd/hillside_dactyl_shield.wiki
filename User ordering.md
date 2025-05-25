# Ordering

I've ordered it at JLC, and these are the steps for that.

## PCB

From the release files, pick the two or four layer folder.
Upload the `xxx_compress.zip` file with the Gerbers to 
[JLCPCB](https://cart.jlcpcb.com) into the "Add gerber file".

-   Base
    -   (Material: FR-4)
    -   Layers: 4   (or 2 for the two layer version)
    -   (Type: Industrial/Consumer)
-   PCB spec
    -   Different designs: 2
    -   Format: Panel by Customer
    -   (Thickness: 1.6 mm. Optionally 1.0 or 1.2 mm, but little reason to)
    -   (Color: green. The only choice for an economical 4 layer PCBA board)
    -   (Material: standard)
    -   Surface finish: Any. No technical need for ENIG for a keyboard.
-   High-spec options
    -   (Impedance Control: No. It isn't needed for such short SPI use)
    -   Confirm production file: yes   (Net necessary, but a good check point)
    -   Mark on PCB (order number): specify location

### Cost of PCB

-   \$12 two layer (Base \$2, two design \$11, confirm +1)
-   \$45 four layer (Base \$7, two design \$44, confirm +1, lead free +5)

## PCBA

If you want a wireless split with just keys and a display,
    you can skip all the PCBA and just hand solder the reset and battery
    switches and the battery JST.

## Order process

### First page

-   (PCB Type: Economic)
-   (Side: Top)
-   (Qty: 5)
-   Tooling: Added by Customer
-   Confirm parts: Yes
-   (Parts selection: Customer)

- Advanced: defaults

### Upload bill of materials and position files

Upload the bill of material and position files from
 the PCBA folder.

### Deselect unneeded components

Some parts are rather expensive to have PCBA installed,
  and others you might not need based on your use.

#### Components easy to hand solder

I would always consider skipping PCBA of the switches, as they are
    easy through-hole components to solder.
To PCBA them requires the more expensive Standard PCBA process.

-   SWxx1 Battery
-   SWxx2 Reset
-   SWxx3 LED

You could also skip the easy battery JST and hand solder it.

-   Jxx1 JST

#### Components hard to hand solder

If you don't ever want a wired split, you can skip the wired split parts.
All of them are listed as extended parts, which are more expensive.

-   Jxx2  Split USB_C
-   Uxx1  SRV05 ESD
-   FBxx2 Ferrite Bead
-   Fxx1  Fuse
-   Dxx1  ESD5Z5V0 diode

That leaves just the Vic connector as an extended cost part.
You may not need it as the display has a duplicate header.

-   Jxx8 Vic

The LED support parts are fairly cheap.
If you're doing PCBA, I would always include them.

-   Qxx1  AO3400A transistor for the bare LED
-   Rxxx  resistors
-   Cxxx  capacitors

Staying with the Economic PCBA,
  you'll get a warning about it missing data for any components you deselect,
  which is fine.

### Cost of PCBA

-   \$0  if skipping PCBA
-   \$20 for setup costs and LED support
-   \$46 for all (split, LED, Vic) except the switches
-   \$90 for all PCBA components
