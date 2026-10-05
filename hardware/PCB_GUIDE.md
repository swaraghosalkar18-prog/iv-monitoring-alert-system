 PCB from Zero (step by step)

We'll design Rev A: a carrier board for an ESP32 DevKit that holds everything neatly. It is realistic for a first PCB.

Step 1: Learn the basics (1-2 days)
A schematic shows the connections. A PCB layout is the physical copper.
Footprint: the physical pad pattern for a part.
Net: a set of connected pins. Ground plane: a copper layer connected to GND.
Watch a beginner KiCad 8/9 tutorial first (e.g. Phil's Lab or Digi-Key's KiCad series on YouTube).
Step 2: Install KiCad

Download KiCad from kicad.org (the current stable version). It includes the schematic editor, PCB editor, and 3D viewer.

Step 3: Define the requirements

Your board must have:

ESP32 DevKit sockets (female headers)
HX711 module connector (or sockets)
Load cell input terminal (4 wires)
Servo connector (3-pin)
Buzzer, 2 LEDs, 1 push button
OLED I2C connector (4-pin)
5 V input (USB-C module or barrel jack/screw terminal)
Step 4: Plan the pins

Avoid the ESP32's strapping pins (GPIO 0, 2, 5, 12, 15) and the input-only pins (34-39) for outputs.

Function	ESP32 GPIO
HX711 DT	16
HX711 SCK	4
Servo PWM	18
Buzzer	25
Green LED	26
Red LED	27
Button (to GND, internal pull-up)	33
OLED SDA	21
OLED SCL	22

Confirm against the pinout of the exact DevKit you own, since 30-pin and 38-pin versions differ in width and layout.

Step 5: Power plan (this prevents most failures)
5 V input → polyfuse → Schottky/reverse-protection → 5 V rail
5 V rail → ESP32 DevKit VIN
5 V rail → servo (with 470-1000 µF bulk capacitor at the connector)
DevKit 3V3 → HX711 VCC, OLED VCC
The servo can pull hundreds of mA when it moves or stalls, so use a ≥2 A supply and keep its power wiring short and thick.
Common ground everywhere, joined sensibly.
Add a power LED with a resistor.
Step 6: Create the KiCad project
File → New Project → iv_monitor_carrier, inside hardware/pcb/ of your repo.
Open the Schematic Editor.
Step 7: Draw the schematic
Press A to add symbols:
Conn_01x15 ×2 (or the pin count of your DevKit) for the ESP32 sockets
Conn_01x04 (HX711 side and OLED), Conn_01x04 (load cell), Conn_01x03 (servo), Conn_01x02 (power in, buzzer)
Resistors (220-330 Ω for LEDs), LEDs, switch, capacitors (470 µF electrolytic, 0.1 µF ceramic), polyfuse, Schottky diode
Press L for net labels (e.g. HX_DT, HX_SCK, SERVO_PWM) instead of drawing every wire. Connect pins by giving them the same label.
Press P for power symbols (+5V, +3V3, GND) and add PWR_FLAG to the power input nets, otherwise ERC will complain.
Add a 0.1 µF capacitor across the HX711 and OLED supplies.
Add pull-up resistors on I2C (4.7 kΩ) only if your OLED module doesn't already have them.
Annotate: Tools → Annotate Schematic.
Run Inspect → Electrical Rules Checker and fix every error.
Step 8: Assign footprints
Tools → Assign Footprints.
Use through-hole parts (pin headers 2.54 mm, THT resistors, or 0805 SMD if you want to practise soldering).
For the ESP32 sockets, measure your DevKit's header spacing (commonly about 25.4 mm for the 30-pin version) and match it. Print the footprint at 1:1 scale on paper and place the real board on it to check.
Step 9: Move to the PCB editor
Tools → Update PCB from Schematic (F8).
Draw the board outline on the Edge.Cuts layer. Start with about 90 × 70 mm and add 3 mm corner radius and four M3 mounting holes.
Define design rules: File → Board Setup → Design Rules:
Signal track: 0.25 mm
Power track (5 V, servo): 0.8-1.0 mm
Clearance: 0.2 mm (the JLCPCB minimum is smaller, but this is safer to solder)
Via: 0.6 mm pad / 0.3 mm drill
Step 10: Place components
Put the ESP32 sockets near the board centre, with the antenna end at the board edge and no copper under or near the antenna.
Put the HX711 and load cell connector on the opposite side from the servo and power section.
Put the servo connector and bulk capacitor near the power input.
Put the OLED connector, LEDs, and button along the edge you'll see and touch.
Step 11: Route
Route power first (wide traces), then the load cell/HX711 signals (short, away from the servo), then everything else (X to start routing).
Use the bottom layer for mostly horizontal tracks and the top for vertical when routing by hand.
Add a ground pour on both layers: Add Filled Zone (B.Cu and F.Cu), net GND, then press B to refill.
Keep the load cell lines away from the servo and its wires.
Step 12: Silkscreen and labels

Label every connector (HX711, SERVO, LOAD CELL, BUZZER, OLED), mark pin 1 and polarity, add the project name, version Rev A, date, and your GitHub URL.

Step 13: Check everything
Inspect → Design Rules Checker and fix all errors.
Open View → 3D Viewer to check part positions and that the DevKit fits.
Print the board 1:1 on paper and place the actual components on it.
Have a second teammate review the schematic against the pin table.
Step 14: Export manufacturing files
File → Fabrication Outputs → Gerbers (all copper, silkscreen, mask, edge cuts) plus Drill Files.
Zip them into iv_monitor_carrier_revA_gerbers.zip.
Export the BOM and a schematic PDF to hardware/.
Commit everything to GitHub.
Step 15: Order
On JLCPCB or PCBWay, upload the zip, and use 2 layers, 1.6 mm, HASL with 5 boards.
Check the preview for correct outline and holes.
For through-hole parts, you'll hand-solder, so there's no assembly option to select.
Delivery to Mumbai typically takes 1-2 weeks, so order early to leave time for a revision.
Step 16: Assembly and bring-up (when the board arrives)
Visual inspection, then check for shorts between 5 V, 3.3 V, and GND with a multimeter before powering.
Solder in order: low parts (resistors, diodes), then capacitors, then headers, then connectors.
Power it without the ESP32 and servo first. Verify 5 V.
Plug in the ESP32 and check 3.3 V at the HX711 header.
Run small test sketches one at a time: (1) blink LED, (2) buzzer, (3) button, (4) OLED, (5) HX711 reading, (6) servo sweep.
Then upload the full firmware and repeat your calibration, because the new wiring changes noise levels.
Step 17: Rev B (optional, if time allows)

Move to an ESP32-WROOM-32E module with a USB-C connector, a CP2102/CH340 USB-UART chip, a 3.3 V regulator, auto-reset transistors, and a battery charger such as TP4056. This is much harder, so only do it after Rev A works.

Common beginner mistakes
Footprint doesn't match the real part (print 1:1 to check)
Servo powered from the ESP32's 3.3 V pin
No bulk capacitor, which causes resets when the servo moves
Wi-Fi antenna area covered with copper
Forgetting to refill zones before running DRC
Not leaving space for fingers to plug the DevKit in and out  