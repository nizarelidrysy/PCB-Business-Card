# Nizar's PCB Business Card

![rendering of the front side of the PCB](front-side-rendering.png)
![rendering of the front side of the PCB](back-side-rendering.png)
![Closeup on the PCBs](Closeup.jpeg) ![Closeup on the PCBs](Closeup2.jpeg)

This repository contains an open hardware business card running open source
software.

I wanted a business card that would do more than sit in a stack on a desk. This project turns the classic contact card into a double-sided USB-A-powered circuit board that lights up, runs simple games, and carries static QR codes and personal Blinq contact details.

The card is built around an STM32G030F6Px microcontroller and a 10-pin charlieplexed LED matrix. That matrix uses 10 GPIO pins to drive 90 LED_0603_1608Metric LEDs arranged as a 10-column by 9-row display. It also includes six tactile controls, a reset button, SWD debugging pads, a 3.3 V regulator, and a PCB edge USB-A connector.

I designed everything in KiCad and made the complete project open source. The final boards were fabricated and SMT-assembled by PCBWay (https://pcbway.com/g/EDoj0N), which made it possible to turn a demanding personal hardware project into something I could actually hand to people.

This project was made possible thanks to PCBWay (https://pcbway.com/g/EDoj0N), who sponsored the fabrication and SMT assembly for this run. When you are packing tight clearances, fine-pitch footprints, an STM32 microcontroller, 90 LEDs, and custom silkscreen artwork into the exact footprint of a business card, manufacturing quality stops being a spec sheet detail and shows up immediately on your desk. Every board came back crisp, flat, and cleanly assembled, with sharp solder mask registration, solid copper pours, accurate drill hits, and legible silkscreen that makes the card feel like a finished product rather than a rough prototype. Turning a wildly impractical idea like a USB-A powered PCB business card into reality gets expensive fast, so having PCBWay back the project not only saved my wallet, it let me focus on the design and firmware instead of fighting manufacturing defects.

## Supplies

The main hardware and SMD components are:

- 1x STM32G030F6Px, TSSOP-20 package
- 1x XC6206P332MR-G 3.3 V linear regulator, SOT-23-3
- 90x LEDs, LED_0603_1608Metric
- 13x 75R resistors, R_0603_1608Metric
- 2x 100 nF capacitors, C_0402_1005Metric
- 1x 4.7 uF capacitor, C_0402_1005Metric
- 2x 10 pF capacitors, C_0402_1005Metric
- 6x diodes, D_SOD-123F
- 1x 32.678 kHz or 32.768 kHz crystal, as listed in the KiCad project, SMD 3215 package
- 7x SW_Push_1P1T_XKB_TS-1187A tactile switches
- 1x USB_A_PCB_Edge_receptacle
- 1x 10-pin 1.27 mm SWD header
- PCB with two copper sides, solder mask, matt-black silkscreen, and edge cuts

The seven tactile switches are:

- SW1: BTN_UP
- SW2: BTN_DOWN
- SW3: BTN_LEFT
- SW4: BTN_RIGHT
- SW5: RST
- SW6: BTN_A
- SW7: BTN_B

## Software stack

- KiCad
- RIOT OS
- GNU Make
- OpenOCD
- J-Link EDU Mini or another compatible SWD programmer
- A USB-A extension cable or USB-A port for board power
- PCBWay KiCad fabrication plugin or direct Gerber upload

## Hardware Tools

- J-Link EDU Mini or compatible SWD debugger
- USB-A extension cable
- Small soldering iron
- Flux and solder paste for optional rework
- Multimeter
- Magnifying light or microscope
- Antistatic mat
- Tweezers

Files (download from the project page):

- Nizar_PCB_BC_POS.csv

## Step 1: Concept, Form Factor, and Schematic Design

I started in KiCad by setting a card-sized PCB outline. The front side carries the interactive LED matrix and tactile controls. The back side carries my name, professional title, contact details, social links, a skills word cloud, and static QR codes.

The USB-A connector is formed from gold-plated PCB edge fingers rather than being a separate packaged connector. This keeps the finished card thin and makes the USB-A plug itself the connection method.

The main controller is the STM32G030F6Px. I chose it for a compact TSSOP-20 footprint, STM32G0 support, and enough GPIO capability for the charlieplexed LED and button matrices.

The STM32 is paired with:

- U2: XC6206P332MR-G for 3.3 V regulation
- Y1: 32.678 kHz or 32.768 kHz SMD crystal
- C1, C4: 100 nF decoupling capacitors
- C2: 4.7 uF capacitor
- C3, C5: 10 pF crystal capacitors
- D1 through D6: D_SOD-123F diode devices
- J1: 10-pin 1.27 mm SWD header
- J2: USB_A_PCB_Edge_receptacle

The repository includes a dedicated board definition for the RIOT port. LED matrix pins PA0, PA1, PA2, PA3, PA4, PA5, PA6, PA7, PA11, and PA12 are used for charlieplexing.

The LED matrix contains 90 LED_0603_1608Metric devices. A charlieplexed arrangement reduces the required drive pins while allowing the matrix to display text, graphics, and game elements.

The matrix is organized as a 10-column by 9-row logical display. The LED coordinates are independent of the diagonal gaps in the electrical schematic, so firmware code can address the display as a normal grid.

The schematic uses R4 through R13 for 75R series values. The exact resistor and LED placement is included in the KiCad project and generated POS file.

The USB-A end is a PCB edge receptacle. The 5 V connection supplies the board through J2, and U2 regulates it to 3.3 V.

A single J1 header provides SWD programming:

- SWDIO
- SWCLK
- Ground
- Reset
- Other standard 10-pin SWD connections

The repository README includes an important warning: with a standard 1.6 mm board and HASL finish, the USB edge connector can be slightly too thin to make perfect contact in every USB socket.

A 2.0 mm board with ENIG would be more mechanically reliable, but it is significantly more expensive and defeats much of the cost-saving purpose of a PCB business card. I used the practical 1.6 mm HASL configuration and added a small amount of solder to the USB contacts if the first board fit loosely.

## Step 2: PCB Layout and Silkscreen Artwork

The first layout task was separating the charlieplexed LED matrix from the control circuitry. I kept the 90 LEDs on the front side and used two copper layers to route power, ground, matrix columns, MCU pins, crystal connections, and control lines.

The LED matrix forces dense routing. The 0603 footprint is small, but the 1608 metric package leaves enough visual separation for silkscreen-free artwork and clear LED spacing.

On the reverse side, I placed:

- Contact information
- GitHub address
- LinkedIn address
- Email address
- Phone number
- Professional title
- A skills word cloud
- PCBWay sponsorship text
- The QR codes
- Small installation arrows for flipping the card into a USB socket

I used the back copper side for the information-heavy artwork and kept the front display clean enough for the LED matrix to remain readable.

The KiCad text objects include:

- Nizar EL IDRYSY
- AI & Data Science Engineer
- nizarelidrysy@gmail.com
- linkedin.com/in/nizarelidrysy
- github.com/nizarelidrysy
- +212618297730
- Flip to insert
- USB
- Make this moment count.

Static QR codes provide quick links without adding firmware-dependent NFC or Bluetooth functionality. The QR codes are real printed graphics, so a standard QR reader must rely on clean silkscreen resolution and sufficient quiet zones.

I reviewed these items before export:

- LED polarity and 0603 package orientation
- STM32 pin assignments
- Charilexplexed matrix connections
- Button matrix connections
- 75R resistor placement
- USB 5 V and 3.3 V power paths
- Ground continuity
- Crystal routing and bypass capacitors
- SWD header pinout
- USB edge finger dimensions
- Board edge clearance
- Silkscreen clearance over solder mask
- QR code size and resolution
- Sharp edges and usable board outline

The board uses KiKit panelization configuration and includes V-score or tab-related project elements for manufacturing. The exported Gerber set contains separate copper, solder mask, silkscreen, paste, and drill files.

In KiCad, I ran the electrical and board design rule checks before generating Gerbers.

For this project, the DRC helped catch:

- Unrouted connections
- Copper clearance violations
- Silkscreen collisions
- Board edge violations
- Suspicious via and pad spacing
- Incorrect footprint assignments
- Missing copper connections

I also inspected a 3D view before ordering. The 3D view cannot replace mechanical USB testing, but it is useful for checking soldered component positions, silkscreen overlap, and overall visual balance.

## Step 3: Fabrication and SMT Assembly Review With PCBWay

I exported the board through the PCBWay fabrication plugin workflow from KiCad. The repository also includes the original Gerbers, BOM, and position files.

For a manual review or a custom order, I upload:

- Nizar_PCB_BC_Gerber.zip
- Nizar_PCB_BC_BOM.xls
- Nizar_PCB_BC_POS.csv
- Nizar_PCB_BC_KiCad project files

I selected standard board production, SMT assembly, the 1.6 mm default thickness, and HASL surface finish. Before confirming the assembly order, I checked the generated footprint list because the USB edge connector is intentionally board-only and the SWD header is intentionally DNP or not assembled.

The PCBWay fabrication and SMT assembly quality was excellent for such a compact, visually dense card. The result felt reliable rather than experimental.

The solder mask registration was clean and consistent. Small LED and resistor pads remained exposed in the correct positions, while copper between exposed features stayed properly protected.

That is especially important on this board because the LED matrix uses many closely spaced 0603 LED_0603_1608Metric devices. Misregistered solder mask would make the layout look messy and could increase the risk of solder bridging.

The copper pours and ground connections were clear and uniform. There was no visible evidence of isolated pads or incomplete pours on the finished card.

The regulator area, USB edge, crystal, SWD header, and matrix routing all showed consistent copper finish.

The STM32G030F6Px TSSOP-20 package has a 0.65 mm pin pitch. Its pads and solder joints looked properly aligned. I could not find solder bridging or misalignment on the fine-pitch IC.

The 0402 and 0603 components were also placed consistently. This is one of the places where professional SMT assembly makes a major difference. Hand placement of 90 LEDs is technically possible, but it would be slow and much more likely to produce alignment errors.

The silkscreen was crisp and readable. The card name, contact details, job title, social addresses, and small labels remained legible.

The QR codes remained visually clean, and the edge labels did not appear blurred or displaced. Fine graphics are a weak point on many inexpensive PCB runs, but this card did not have that problem.

### Edge Straightness and Form Factor

The straight edges and USB-A edge fingers were clean. The board outline matched the intended card dimensions, and the removable panel sections left no major manufacturing artifacts.

The USB edge finger finish may be a little thin with the standard 1.6 mm HASL option. I tested the fit in a USB-A extension cable before soldering or modifying anything.

If the card is loose, adding solder to the USB fingers can increase edge thickness. This is an inexpensive adjustment, but it must be done carefully to preserve the finger spacing and avoid short circuits.

My overall impression is very positive. The order was straightforward, the SMT assembly saved me hours of tedious hand placement, and the completed boards felt mechanically consistent.

The important result is that a dense, tight-form-factor card arrived as a functional-looking and professionally assembled board rather than a pile of fragile components. PCBWay's solder mask, silkscreen, copper, assembly placement, and edge work all contributed to a reliable finished product.

PCBWay sponsored the fabrication run. That support made this particular build practical. A small run of this complexity would otherwise be much more expensive and more difficult to justify.

## Step 4: Firmware, Flashing, and First Power-Up

The software is in the software/RIOT-based-apps directory. The project includes:

- software/RIOT-based-apps/apps/hello-world
- software/RIOT-based-apps/apps/games
- software/RIOT-based-apps/apps/flappy-led
- software/RIOT-based-apps/apps/ledmon-says
- software/RIOT-based-apps/apps/button-demo
- software/RIOT-based-apps/apps/button-demo-rollover
- software/RIOT-based-apps/boards/business-card
- software/RIOT-based-apps/modules/led_matrix
- software/RIOT-based-apps/modules/button_matrix
- software/RIOT-based-apps/modules/led_matrix_games

The default application is the games launcher. It currently offers:

- Flappy LED
- LEDmon says

The games application scrolls a Menu message, then displays the name of the selected game. BTN_UP and BTN_DOWN change the selection, and BTN_A starts the game.

The hello-world application is the simplest firmware test. It initializes the LED matrix and prints text to the matrix.

The source uses:

- led_matrix_init()
- led_matrix_fb_clear()
- led_matrix_text()
- led_matrix_fb_switch()

It displays the word "IoT" with a controlled brightness ramp.

### Flashing with SWD

The repository uses RIOT board settings for OpenOCD and J-Link:

- BOARD := business-card
- CPU := stm32
- CPU_MODEL := stm32g030f6
- PROGRAMMER := openocd
- OPENOCD_DEBUG_ADAPTER := jlink
- Target configuration: stm32g0x.cfg

To flash the hello-world application:

1. Clone the RIOT-based-apps directory.
2. Connect J-Link EDU Mini pins to J1 from the underside.
3. Rotate or reposition the programmer until all pins make reliable SWD contact.
4. Supply power through an extension cable or USB-A port.
5. Open a terminal in the hello-world application directory.
6. Run:

   ```sh
   make flash
   ```

The board Makefile selects the business-card board and external board and module directories.

Before inserting the board into a USB port, I recommend using a USB-A extension cable and checking power visually.

1. Measure 5 V at the USB input if possible.
2. Confirm 3.3 V at U2 output.
3. Verify ground continuity.
4. Check that no components become unusually hot.
5. Reconnect SWD power if needed.
6. Insert the card into the USB-A extension cable.

The 90 LEDs should initialize with the default games menu or selected demo. The hello-world application should display "IoT" with changing brightness.

Use the button-demo first if you are diagnosing hardware. It lights specific LED regions for BTN_UP, BTN_DOWN, BTN_LEFT, BTN_RIGHT, BTN_A, and BTN_B.

The button matrix uses GPIO pins PB7, PB4, and PB0. It can report the six buttons through a three-line matrix.

Useful test order:

1. Test SW5 RESET.
2. Test BTN_UP.
3. Test BTN_DOWN.
4. Test BTN_LEFT.
5. Test BTN_RIGHT.
6. Test BTN_A.
7. Test BTN_B.
8. Check individual LED groups.
9. Test each game.
10. Adjust firmware brightness if needed.

The LED matrix uses 4-bit brightness levels with 16 brightness values. It is fast enough for text and games while still controlling power.

If no LEDs turn on:

- Check for 5 V at the USB edge input.
- Check U2 output for 3.3 V.
- Check STM32 reset and ground connections.
- Verify that SW5 is not held low.
- Confirm firmware was flashed to the STM32G030F6Px.
- Check for solder bridges near TSSOP-20 pins.

If only some LEDs work:

- Check LED polarity.
- Check charlieplexed matrix connections.
- Check matrix pins PA0 through PA7, PA11, and PA12.
- Inspect individual 0603 solder joints.
- Re-run the 75R resistor and diode orientation checks.

If the buttons do not respond:

- Confirm PB7, PB4, and PB0 wiring.
- Test for pressed or stuck matrix positions.
- Check all seven tactile switch footprints.
- Verify the button matrix is initialized.
- Avoid pressing multiple buttons in a rollover test until the firmware behavior is confirmed.

If the USB fit is loose:

- Add a very small amount of solder to the outside USB fingers.
- Confirm the added solder remains smooth and centered.
- Retest in the extension cable.
- Do not short adjacent contacts.

## Step 5: Open Source Files and Making Your Own

The complete project is open source on GitHub, the repository includes:

- KiCad schematics
- LED matrix sub-schematic
- KiCad PCB layout
- Custom USB-A edge connector footprint
- Custom symbols
- Gerber and drill files
- BOM spreadsheet
- Position CSV
- KiCad project settings
- Front and back renderings
- RIOT OS board files
- RIOT OS applications
- LED matrix module
- Button matrix module
- Game applications
- License information

### To Make Your Own Card

1. Fork or clone the repository.
2. Open the KiCad project in Nizar_PCB_BC_KiCad.
3. Replace Nizar EL IDRYSY with your name.
4. Replace the email, phone, GitHub, LinkedIn, and professional title text.
5. Replace or remove the static QR codes.
6. Update the skill word cloud and sponsor text.
7. Check all USB, SWD, LED, and STM32 pin assignments.
8. Run KiCad ERC and DRC.
9. Export Gerbers, BOM, and position files.
10. Upload the files to a PCB fabricator with SMT assembly.
11. Flash the board with the RIOT software.

A v2 can also replace the personal artwork with a fully personal logo or project QR code. Static QR codes work well for a card, but the printed contact details should remain readable even if a QR code is damaged or outdated.

This is not a reasonable replacement for a 50-cent paper business card. The USB edge geometry, 90 LEDs, fine-pitch STM32, SMT assembly, double-sided artwork, regulator, crystal, tactile switches, and PCB fabrication all make it expensive, time-consuming, and occasionally inconvenient.

It is also exactly the kind of project that should cost too much.

It is a conversation piece, a soldered portfolio item, and a functional little PCB toy. It is not a cost-efficient method of distributing a phone number.

PCBWay sponsoring the PCB run made this version possible. The sponsorship removed a major barrier and allowed me to test a complete professional SMT build rather than stopping at a schematic or Gerber preview.

## Step 6: Conclusion & Final Thoughts

This project works because it combines several disciplines in one object:

- Hardware design
- KiCad schematic and PCB layout
- 0603 and 0402 SMT components
- USB-A edge manufacturing
- Solder mask and silkscreen artwork
- Static QR codes
- STM32G0 firmware
- RIOT OS development
- SWD debugging
- Charileplexed LEDs
- Charileplexed buttons
- Open source documentation

The biggest success was the complete experience. It does not just look like a PCB business card. It boots into firmware, runs games, responds to tactile controls, carries static links, and demonstrates the hardware in a small physical format.

The biggest lesson was that the USB-A connector is the most visible manufacturing tradeoff. A 2.0 mm ENIG board would make the edge more robust, but the standard 1.6 mm HASL configuration plus careful USB contact soldering is the more practical choice for this application.

For a v2, I would tweak the following:

- Use a 2.0 mm PCB or reduced USB footprint if cost allows
- Improve the USB edge fingers for a more universal fit
- Move or enlarge the QR codes for better phone-camera scanning
- Increase silkscreen spacing around the LED matrix
- Add a more recognizable power-on pattern
- Improve crystal labeling and confirm the exact 32.768 kHz component value
- Add a low-power sleep mode
- Add a small battery-free USB event counter or visitor-triggered animation
- Reduce the BOM by simplifying unused diode positions
- Add a BLE or NFC module only if the added cost feels justified
- Include a stronger 5 V to 3.3 V test point
- Document the exact surface finish and thickness in the KiCad project
- Add default and low-brightness firmware modes

The card may be impractical compared with paper, but that is part of the appeal. It makes me explain who I am, what I build, and why this strange USB-shaped card is worth keeping.

---

<div align="center">
  <p>Engineered with dedication by Nizar EL IDRYSY ❤️</p>
</div>
