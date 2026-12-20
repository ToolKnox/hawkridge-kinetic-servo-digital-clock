# Kinetic Seven-Segment Servo Clock with Arduino Mega

![Photo of the finished kinetic clock: a white face with four seven-segment digits whose white segments stand out from the face](images/cover.jpg)

A desk clock that shows the time with moving parts instead of light. Each of the four seven-segment digits is built from white printed segments sitting in a white face; 30 SG90 micro servos push the segments forward or pull them back through small rack-and-pinion gears, so the digits appear as depth and shadow. An Arduino Mega 2560 with a sensor shield drives all the servos and a DS3231 real-time clock keeps the time, also when the clock is unplugged. The finished face is about 385 x 170 mm.

Remix of [Kinetic & Digital Clock (Arduino + 3D Print)](https://www.instructables.com/Kinetic-Digital-Clock-Arduino-3D-Print/) by alstroemeria (Jacky Mok), updated/refurbished for modern use. Print files unchanged.

## Install and build guide

The two sketches the guide flashes are in `firmware/` (`firmware/calibration` and `firmware/kinetic_clock`); they compile for the Arduino Mega 2560 but have not been run on a physical build by Hawkridge. The 9 print files are in `print-files/`. The files attached to the original Instructable (print files, the author's step photos and the article sketches rebuilt as files) are in `source/upstream/`.

This clock shows the time with depth instead of light. The face is white, and so are the 30 segments that sit in it.
Behind every segment is an SG90 micro servo with a small printed gear; the gear drives a rack on the back of the
segment, so turning the servo pushes the segment forward or pulls it back. Four digits of seven segments plus two colon
dots make 30 servos. An Arduino Mega 2560 with a sensor shield drives them, and a DS3231 real-time clock module keeps the
time when the clock is unplugged. The finished face is about 385 x 170 mm.

### What you need

- The printed parts (section 2), white PLA. A replication of this clock used about 655 g of filament and 85 print hours.
- Everything in the Bill of Material: Arduino Mega with USB cable, Mega sensor shield V2.0, DS3231 module and a CR2032
  cell, 30 SG90 servos, the 5 V 10 A adapter with a barrel-jack screw-terminal adapter and 18 AWG wire, a USB charger
  for the Mega, a 10 k potentiometer module for calibration, female-female jumper wires, glue and cable ties.
- Tools: a small Phillips screwdriver, flush cutters, a multimeter.
- A computer with the Arduino IDE 2.x.

### 1. Install the software and flash

The `firmware/` folder in this repository holds two sketches:

- `firmware/calibration` - moves one servo with the potentiometer so you can find its angles (section 5).
- `firmware/kinetic_clock` - the clock. It is the original sketch from the article with two fixes: it shows the RTC
  time (the article version shows a test counter that counts up from 1200), and a loop that read past the servo list
  is corrected. Set `SHOW_COUNTER_DEMO` to 1 at the top if you want the counter for testing.

Both build for the Arduino Mega 2560 (board "Arduino Mega or Mega 2560", processor ATmega2560). They need two libraries:

1. **Servo** - built into the Arduino IDE (Library Manager: "Servo" by Arduino).
2. **DS3231 by Rinky-Dink Electronics** - download `DS3231.zip` from http://www.rinkydinkelectronics.com/library.php?id=73
   and install it with Sketch > Include Library > Add .ZIP Library. The Library Manager also offers libraries named
   "DS3231" by other authors; they have a different interface and the clock will not compile with them. Remove any
   other DS3231 library first.

Flash `firmware/calibration` first. You will need the clock sketch only after calibration.

### 2. Print the parts

| Part | File | Qty |
|---|---|---|
| Face, left half | face-1.stl | 1 |
| Face, right half | face-2.stl | 1 |
| Digit panel | back.stl | 4 |
| Colon panel | back-2.stl | 1 |
| Servo bracket | servo.stl | 30 |
| Gear | gear.stl | 30 |
| Vertical segment | segment-1.stl | 16 |
| Horizontal segment | segment-2.stl | 12 |
| Colon dot | segment-3.stl | 2 |

The article lists two of face-2; the two face files are the left and right halves of one face, so print one of each.
Each half is about 195 x 170 mm, so the printer bed must take that. Print the face halves and the segments with their
front face down on the bed for the cleanest visible surface, and print everything in white so the digits read as
shadow on white. The parts slide and snap together; no screws are needed apart from the ones that come with the servos.

### 3. Prepare the 30 servos

1. Screw each servo into a bracket from below with the two screws that come with it (60 screws in total).
2. Take a single-arm horn from each servo bag and cut the arm off with flush cutters, so only the hub with a short stub
   is left. Press it into the pocket in the back of a gear. A drop of super glue keeps it in place.
3. Do not fit the gears on the servos yet: the servos need calibrating first.

### 4. Wiring and power

The sensor shield plugs onto the Mega. Every Mega pin has its own three-pin header on the shield (G, V, S). Plug each
servo with the brown wire on G, red on V and orange on S.

#### Pin map

Digits are counted from the right, as the article does: the first digit is the minute ones.

| Digit | Mega pins (segments A to G) |
|---|---|
| Minutes, ones (rightmost) | 2, 3, 4, 5, 6, 7, 8 |
| Minutes, tens | 9, 10, 11, 12, 13, 14, 15 |
| Colon dots | 16 and 17 |
| Hours, ones | 22, 23, 24, 25, 26, 27, 28 |
| Hours, tens (leftmost) | 29, 30, 31, 32, 33, 34, 35 |

Segment order inside a digit is the usual one: A top, B upper right, C lower right, D bottom, E lower left, F upper
left, G middle. When you wire from the back the digit is mirrored, so check left and right twice.

| DS3231 pin | Connect to |
|---|---|
| SDA | S pin of the shield header for pin 20 (SDA) |
| SCL | S pin of the shield header for pin 21 (SCL) |
| VCC | V pin of the header for pin 20 (5 V) |
| GND | G pin of the header for pin 20 |

If your shield has a separate header marked IIC (SDA, SCL, VCC, GND), you can use that instead.

Most ZS-042 boards charge the coin cell from VCC through a diode and a small 200 ohm resistor (marked 201). That is
meant for rechargeable cells; a normal CR2032 must not be charged. Before you fit the cell, snip that resistor off the
board with the flush cutters. If your board has no such resistor, skip this. Then put the CR2032 in the holder.

#### Power for 30 servos

Do not run the servos from the Mega or from a phone charger. An SG90 draws a few hundred milliamps while it moves, and
when the time rolls over (19:59 to 20:00) almost every segment moves at once, so 30 servos can pull 7 to 8 A. The sketch
switches each servo off once it has reached its position, so the clock draws very little between minute changes.

1. Use the 5 V 10 A (50 W) plug-in adapter. Screw two 15 cm lengths of 18 AWG wire into the barrel-jack adapter (red to
   +, black to -) and the other ends into the shield's 2-pin power terminal, + to the side marked VCC or +.
2. If the shield has a power-select jumper next to the terminal, remove it, so the servo rail takes power only from the
   terminal and not from the Mega.
3. Power the Mega separately through its USB cable from the USB charger (or your computer while flashing). The ground
   is shared through the shield.
4. Before you plug in any servo: plug in the 5 V adapter and measure between a V pin and a G pin on the shield. You
   should read about +5 V. A negative reading means the two wires are swapped.

### 5. Calibrate every servo

Cheap servos all stop at slightly different angles, so the clock keeps two angles for every servo: the first number is
the "off" position and the second the "on" position. The values in the article are for the author's servos and will
not match yours.

1. Plug the potentiometer module into the A0 header of the shield (G, V, S) with three female-female jumper wires.
2. With `firmware/calibration` flashed, open the Serial Monitor at 9600 baud. At start-up the sketch sends every servo
   to the angles in its own table, then hands control to the knob.
3. Type the Mega pin number of a servo (for example 2) and press Enter. The knob now moves that servo, and the monitor
   prints the angle.
4. Fit the gear and the segment as in section 6, then turn the knob to find the angle where the segment is where you
   want it "off" and where you want it "on". Write both numbers down, per pin.
5. Repeat for all 30 pins. Then open `firmware/kinetic_clock` and enter your numbers in `SEGMENT_INTERVALS`
   (four digits from the right, seven segments A to G each, `{off, on}`) and in `COLON_INTERVAL`.

### 6. Assemble

1. Snap seven servo brackets into each digit panel and two into the colon panel. To take a bracket out again, squeeze
   the snap catch with pliers.
2. Slide the four digit panels and the colon panel into the back of the face. The guides in the face line them up.
3. Turn every servo to the 180 degree end of its travel (the knob fully over in the calibration sketch), then push each
   segment into its socket from the front. You should feel the gear take the rack with a light, even resistance.
4. Bundle the servo leads of each digit with cable ties so they cannot catch on a rack.

### 7. Set the time and run the clock

1. Open the example File > Examples > DS3231 > Arduino > DS3231_Serial_Easy that came with the library. In `setup()`
   the lines `rtc.setTime(...)` and `rtc.setDate(...)` start with `//`, so they do nothing yet. Remove the `//` from
   both, set `rtc.setTime(hour, minute, 0)` to the current time plus about one minute (24 h format) and
   `rtc.setDate(day, month, year)` to today, then upload it. When the Serial Monitor (115200 baud) shows the right
   time, the clock module is set. Upload the clock sketch next, so the time is not set again at the next reset.
2. Upload `firmware/kinetic_clock`. At start-up every segment goes to its "off" position and the colon comes out. The
   digits then show the time in 24 h format; a leading zero on the hours stays hidden.
3. The DS3231 keeps the time on its coin cell. You only need to set it again after changing the cell.

### Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Sketch does not compile, rtc has no getTimeStr | wrong DS3231 library | remove other DS3231 libraries, install the Rinky-Dink ZIP |
| Clock counts up from 1200 | SHOW_COUNTER_DEMO is 1 | set it to 0 and upload again |
| Mega resets when segments move | servos fed from the Mega | servos on the 10 A adapter, jumper removed, Mega on USB |
| One digit shows mirrored shapes | leads swapped left and right | check the pin map from the front of the clock |
| Segment sticks or chatters | off/on angle beyond the rack | recalibrate that pin with a few degrees less travel |
| Time wrong after a power cut | flat or missing CR2032 | fit a new cell and set the time again |

## Bill of Material and build guide (PDF)

- **Bill of Material (web page):** [open in the browser](https://toolknox.github.io/hawkridge-kinetic-servo-digital-clock/bill-of-material.html) - click straight through to each part.
- More Hawkridge builds: [browse every project with its parts list](https://toolknox.github.io/?utm_source=github&utm_medium=readme&utm_campaign=kinetic-servo-digital-clock)
- [Bill of Material (PDF)](docs/Kinetic%20Seven-Segment%20Servo%20Clock%20with%20Arduino%20Mega%20-%20Bill%20of%20Material.pdf) - every part to buy, with shop links.
- [Build Guide (PDF)](docs/Kinetic%20Seven-Segment%20Servo%20Clock%20with%20Arduino%20Mega%20-%20Build%20Guide.pdf)

## Repository contents

- `firmware/` - the two sketches the guide uses: `calibration` and `kinetic_clock` (the article's clock sketch, set to show the RTC time and with a loop bound fix). Compile-tested for the Arduino Mega; not yet run on a physical build by Hawkridge.
- `print-files/` - the 9 print files (STL) this build uses: back, back-2, face-1, face-2, gear, segment-1, segment-2, segment-3 and the servo bracket, unchanged from the original.
- `source/upstream/` - the files attached to the original Instructable (`Instructable, published 2021-07-17`): the 10 STL files in `files/` (`colon-back.stl` is identical to `back-2.stl`), the author's step photos in `images/`, and the two inline sketches from steps 7 and 8 rebuilt as files in `code/` (line breaks only).
- `docs/` - this build guide as Markdown and PDF, the Bill of Material PDF, the upstream file manifest with hashes, the Instructable record and its licence record.
- `images/` - cover image.

## Credits and license

Original design, files and photos: alstroemeria (Jacky Mok), Kinetic & Digital Clock (Arduino + 3D Print) - https://www.instructables.com/Kinetic-Digital-Clock-Arduino-3D-Print/ (Instructable `Instructable, published 2021-07-17`).

Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0) - see `LICENSE.md`. The original Instructable, its print files, inline sketches and photos were published by alstroemeria (Jacky Mok) under CC BY-NC-SA 4.0 (Instructables licence record in `docs/upstream-license.txt`). This remix, including the sketches in `firmware/`, is shared under the same licence: credit the original author, non-commercial use only, and share changes under the same terms. The DS3231 library the sketches use is by Rinky-Dink Electronics (Henning Karlsen, CC BY-NC-SA 3.0, http://www.rinkydinkelectronics.com/library.php?id=73); it is linked, not included.

Changes in this repository: a new build guide (libraries and flashing first, printing, servo preparation, calibration of every segment, assembly, wiring and the pin map, a 5 V 10 A supply sized for 30 servos with the Mega on its own USB supply, the RTC charge resistor removed for a CR2032, setting the time and troubleshooting), a Bill of Material with US-available parts, the article sketches rebuilt as files that compile for the Arduino Mega, and `firmware/kinetic_clock` showing the RTC time instead of the article's test counter, with a bounds fix in its detach loop. The firmware is compile-tested for the Mega and has not been run on a physical build by Hawkridge. Print files unchanged.
