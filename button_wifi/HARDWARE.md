# Human Fruit Machine — Hardware & Wiring

Booth controller = one **ESP32 DevKit V1 (30-pin, WROOM-32, USB-C)**. It hosts the web app
(WiFi AP + web server), reads the five buttons, and drives the WS2812B reel
lights and the button LEDs. Firmware: `button_wifi.ino`.

## Power — one USB power bank, no mains, no 12 V

The illuminated buttons were sold as "12 V", but each LED module is just a
5 mm LED with a series resistor. Swapping that resistor (**742 Ω → 220 Ω**)
lets the LED run from **3.3 V**, so the button LEDs are driven **directly from
ESP32 GPIO pins**. That removes the 12 V supply entirely — the whole machine
runs from a **single 5 V USB power bank**.

```
   USB power bank (5V, >=3A)
        |
        +--- 5V ---> ESP32  (5V / VIN pin)  --> on-board 3.3V reg --> logic
        |                                        (3.3V GPIO highs drive button LEDs)
        +--- 5V ---> WS2812B strips (V+)   <-- straight from the bank, NOT via the ESP32
        |
        +--- GND --> common ground to EVERYTHING  (ESP32, strips, buttons)
```

Rules:
- **Strip 5 V comes straight from the bank**, not through the ESP32 board — the
  strip can pull amps the ESP32's traces shouldn't carry.
- **Common ground** between bank, ESP32 and strips, or nothing works.
- Keep `LED_BRIGHT` ≤ 160. 216 reel LEDs at a capped brightness draw ~1.5–2 A
  typical; a 5 V / 3 A bank is fine. (Full white on every LED would be ~13 A —
  which is why brightness is capped and effects are colourful, not white.)
- Button LEDs sink only a few mA each (direct from GPIO), so they add nothing
  meaningful to the budget.

## GPIO allocation

**Buttons** — 5 in a row, left→right: **blue · white · green · yellow · red**.

| Function | GPIO (board label) | Direction | Wiring |
|---|---|---|---|
| Blue switch | 33 (D33) | input, pull-up | switch → GND |
| White switch | 25 (D25) | input, pull-up | switch → GND |
| Green switch | 26 (D26) | input, pull-up | switch → GND |
| Yellow switch | 27 (D27) | input, pull-up | switch → GND |
| Red switch (SPIN) | 14 (D14) | input, pull-up | switch → GND |
| Blue LED | 21 (D21) | output (PWM) | GPIO → 220 Ω (in module) → LED → GND |
| White LED | 19 (D19) | output (PWM) | GPIO → 220 Ω (in module) → LED → GND |
| Green LED | 18 (D18) | output (PWM) | GPIO → 220 Ω (in module) → LED → GND |
| Yellow LED | 5 (D5) | output (PWM) | GPIO → 220 Ω (in module) → LED → GND |
| Red LED | 17 (TX2) | output (PWM) | GPIO → 220 Ω (in module) → LED → GND |

**Plug groups (30-pin DevKit V1, USB at the bottom).** The five switches are five
adjacent pins on the LEFT edge (D33 D25 D26 D27 D14, top to bottom, blue to red),
and the five lamps are five adjacent pins on the RIGHT edge (D21 D19 D18 D5 TX2,
top to bottom, blue to red). Use one 5-way socket on each side. Grounds are not
adjacent, so take all switch and lamp grounds to a common ground block with one
wire to a board GND.

**LED strips (WS2812B, 5 V)** — data from GPIO, power from the bank:

| Zone | GPIO | Notes |
|---|---|---|
| Reel-window borders ×3 | 23 | one chain, left→right (win1 DOUT→win2 DIN→win3 DIN) |
| Top cabinet | 13 | optional ambient zone |
| Main panel | 4 | optional ambient zone |
| Buttons panel | 16 | optional ambient zone (WROOM only) |

**Other:** onboard LED = GPIO 2 (AP-up / sync activity).

Set `NUM_TOP / NUM_MAIN / NUM_BTNPANEL / NUM_REEL` in `button_wifi.ino` to your
real segment counts. A 25 × 35 cm window border ≈ 72 LEDs at 60 LEDs/m.

## Wiring each part

**Button switch** (needs no power):
```
   GPIO 14 (red) ----[ COM ]  button  [ NO ]---- GND
```
Internal pull-up holds the pin high; pressing pulls it to GND. Repeat for the
other four switches on their GPIOs. Daisy-chain all the COM terminals to one
GND pin.

**Button LED** (3.3 V, direct from GPIO — resistor is inside the module):
```
   GPIO 17 (red LED) ----[ 220 Ω + LED, in the button ]---- GND
```
Software PWM (`ledcWrite`) gives breathing / flashing / countdown / win
effects. Not permanently lit.

**Reel strip** (per joint: 3 wires, direction matters):
```
   GPIO 23 --[330 Ω]--> DIN [win1] DOUT --> DIN [win2] DOUT --> DIN [win3]
   5V (bank) ---------> V+ on each window (in parallel)
   GND -------------------> GND on each window (in parallel)
```
1000 µF cap across 5 V/GND near the first window.

## ESP32 DevKit V1 (30-pin, CP2102, USB-C) pin-out

Labels as printed on the board, USB socket at the bottom. Assignments marked ●.

```
                  ┌───────── USB-C ─────────┐
                  │  [ ESP-32 module ]      │
   EN             ─┤                        ├─ D23   (reel strip data, later)
   VP (36)        ─┤                        ├─ D22
   VN (39)        ─┤                        ├─ TXO   (USB serial, leave alone)
   D34 (in only)  ─┤                        ├─ RXO   (USB serial, leave alone)
   D35 (in only)  ─┤                        ├─ D21   ● BLUE   lamp
   D32            ─┤                        ├─ D19   ● WHITE  lamp
 ● D33 BLUE   sw  ─┤                        ├─ D18   ● GREEN  lamp
 ● D25 WHITE  sw  ─┤                        ├─ D5    ● YELLOW lamp  (boot pin, OK for a lamp)
 ● D26 GREEN  sw  ─┤                        ├─ TX2   ● RED    lamp  (GPIO 17)
 ● D27 YELLOW sw  ─┤                        ├─ RX2   (GPIO 16: buttons-panel strip, later)
 ● D14 RED    sw  ─┤                        ├─ D4    (main-panel strip, later)
   D12 (boot pin) ─┤                        ├─ D2    ● onboard LED
   D13            ─┤ (top-cabinet strip)    ├─ D15   (boot pin, leave free)
   GND            ─┤                        ├─ GND
   VIN (5 V in)   ─┤                        ├─ 3V3
                  └─────────────────────────┘
```

Left edge top to bottom: **switches D33 D25 D26 D27 D14** (blue white green yellow red).
Right edge top to bottom: **lamps D21 D19 D18 D5 TX2** (blue white green yellow red).
Each group of five is five adjacent pins, so one 5-way socket per side.

`D34`, `D35`, `VP`, `VN` are input-only with no pull-ups: never put a switch there.
`TXO`/`RXO` carry the USB serial. `D12`, `D15` and `D5` are boot-strapping pins.
Strip pins (D23 reels, D13 top, D4 main, RX2 buttons panel) are assigned in the
firmware but nothing is wired to them yet.

## Quick sanity checklist

- [ ] USB bank → ESP32 5V pin **and** strips (parallel), common GND.
- [ ] All five switch COMs → GND; NOs → their GPIOs (blue 33, white 25, green 26, yellow 27, red 14).
- [ ] All five LEDs → their GPIOs (blue 21, white 19, green 18, yellow 5, red 17), resistor inside the module.
- [ ] Reel windows chained on GPIO 23, left→right, 330 Ω on the data line.
- [ ] `NUM_REEL` etc. set to real counts; `LED_BRIGHT` ≤ 160.
- [ ] On power-up the self-test chases the button LEDs then races the reels —
      if a button LED or window stays dark, that connection is the problem.
