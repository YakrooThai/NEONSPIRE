# NEONSPIRE – a Tiny Cyberpunk City Tower

**One button. Three worlds.**

A 3D-printed desk tower with five screens, 31 RGB LEDs, a pixel-art city where it rains, and its own soundtrack. Everything runs on one Raspberry Pi from one Python file.

![NEONSPIRE cover](images/cover.jpg)

▶ **Video:** [EP1 – Building the tower](LINK) · [Short teaser](LINK)
📄 **Full build guide:** [Instructables](https://www.instructables.com/NEONSPIRE-a-Living-Cyberpunk-Tower/)

---

## Sponsored by JLCPCB – Ready to Turn Your DIY Circuit into a Real PCB?

NEONSPIRE started on a perfboard, and its controller board is now being redesigned as a real PCB and made by **JLCPCB**.

Built a great circuit on a breadboard or perfboard — or finished the schematic for your latest DIY electronics project — and now want a clean, manufacturable PCB? Turning a schematic into a board that routes cleanly, passes DRC, and fabricates reliably takes experience in component placement, routing, and DFM. That's where a professional [PCB layout service](https://design.jlcpcb.com?from=Yakroo108) can save you hours of iteration.

**JLCPCB PCB Layout Service** turns your schematic into production-ready PCB design files. Upload your schematic and board requirements, and professional engineers handle component placement, routing, optimization, and DRC, delivering source documents, Gerber files, BOM, and CPL — with DFM optimization when you place a PCB or PCBA order with JLCPCB.

**[Get $105 Coupon→](https://jlcpcb.com/promotion/1776849103?from=Yakroo108_105)**

The EasyEDA project for the NEONSPIRE board goes in [`04_PCB/`](04_PCB/) (EP2).

---

## Three modes, one switch

| 1 · Dashboard | 2 · Picture frame | 3 · Cyberpunk city |
|:---:|:---:|:---:|
| ![Mode 1](images/mode1_dashboard.jpg) | ![Mode 2](images/mode2_photoframe.jpg) | ![Mode 3](images/mode3_city.jpg) |
| Clock, CPU, temperature, RAM, live graphs. Side screens: HUD, Radar, Code Rain, Synthwave | Your pictures, 12 s each, cross-fade and slow pan, across all 5 screens | Three pixel floors, live rain (snow at Christmas), side windows and music |

Each press of the latching switch moves to the next mode: 3 → 1 → 2 → 3. The mode is saved, so the tower comes back in the same mode after a reboot.

---

## Hardware

| Part | Qty | Notes |
|---|---|---|
| Raspberry Pi 3 Model B+ | 1 | Runs everything |
| 6.86" USB bar screen (1280 × 480) | 1 | Mounted vertically as 480 × 1280, USB ID 0416:5302 |
| ST7735 1.8" TFT, SPI (128 × 160) | 4 | Side windows |
| WS2812 LED strip | 23 LEDs | Base underglow |
| WS2812 LED bar | 8 LEDs | Roof, chained after the base |
| Latching push switch | 1 | Mode switch |
| Level shifter or 330 Ω resistor | 1 | LED data line |
| 5 V supply for the LEDs, 2 A or more | 1 | 31 LEDs at full white ≈ 1.9 A |
| Raspberry Pi power supply | 1 | Separate from the LED supply |
| Small amplifier + speaker | 1 | 3.5 mm jack |
| 3D-printed parts | – | Orange, grey and black PLA |

## Wiring

![Wiring diagram](images/wiring.jpg)

Physical header pin numbers; GPIO numbers are BCM.

| Signal | GPIO | Pin |
|---|---|---|
| SPI clock (all 4 TFT) | GPIO11 | 23 |
| SPI data (all 4 TFT) | GPIO10 | 19 |
| DC / A0 (all 4 TFT) | GPIO24 | 18 |
| RESET (all 4 TFT) | GPIO25 | 22 |
| CS top-left / top-right | GPIO8 / GPIO7 | 24 / 26 |
| CS bottom-left / bottom-right | GPIO5 / GPIO6 | 29 / 31 |
| LED data (PCM) | GPIO21 | 40 |
| Mode switch (to GND pin 34) | GPIO16 | 36 |

LED data runs base strip DIN → base DOUT → roof bar DIN. In the code, LEDs 0–22 are the base and 23–30 are the roof. Join the LED supply ground with the Pi ground.

> **Why GPIO21?** It drives the LEDs from the PCM channel instead of PWM (GPIO18), so the Pi's headphone jack still works for the music.

---

## Software setup

**1. Enable SPI and audio** in `/boot/firmware/config.txt` (older OS: `/boot/config.txt`), then reboot:

```
dtparam=spi=on
dtoverlay=spi0-0cs
dtparam=audio=on
```

**2. Install:**

```bash
sudo apt install -y python3-pil.imagetk python3-tk python3-opencv python3-usb python3-libusb1 mpv
sudo pip3 install --break-system-packages rpi_ws281x
```

**3. Files in one folder:**

```
towerledv36.py
NeonSpire_rooms_bg_480.png   # the three floors
side/                        # side window pictures
photos/                      # mode 2 pictures
Cyberpunk.mp3                # mode 3 music (add your own track)
```

**4. Run:**

```bash
sudo -E python3 towerledv36.py           # saved mode (first run: mode 3)
sudo -E python3 towerledv36.py --mode1   # dashboard
sudo -E python3 towerledv36.py --mode2   # picture frame
sudo -E python3 towerledv36.py --mode3   # cyberpunk city
sudo -E python3 towerledv36.py --snow    # force snow (or --rain)
```

`sudo` is needed for the LEDs; `-E` keeps the desktop display. Without sudo it runs without LEDs.

**Settings** near the top of `towerledv36.py`: `MUSIC_VOLUME = 70`, `LED_BRIGHTNESS = 70`, `N_BASE = 23`.

### Troubleshooting

| Problem | Fix |
|---|---|
| "USB busy" | Another copy is still running: `sudo pkill -f towerled` |
| One side screen shows another's picture | Check that screen's CS wire |
| Extra LED colour on the roof bar | `N_BASE` must match your base strip |
| No music | Mode 3 only; check `dtparam=audio=on` and that mpv is installed |

---

## Repository layout

```
01_CAD/          FreeCAD files + STEP
02_STL/          printable parts
03_Electronics/  wiring diagram, parts list
04_PCB/          EasyEDA project (EP2)
05_Software/     towerledv36.py
06_Pixel_Art/    rooms + side window pictures
images/          pictures for this README
```

## Gallery

| | | |
|:---:|:---:|:---:|
| ![CAD](images/cad_front.jpg) | ![Real tower](images/tower_front.jpg) | ![Side windows](images/side_windows.jpg) |
| FreeCAD design | The real tower | Side windows |
| ![Lighting](images/lighting.jpg) | ![Side view](images/side_view.jpg) | ![Mode switch](images/mode_switch.jpg) |
| Roof bar + underglow | Pipes and brackets | The mode switch |

---

## Video series

- **EP1** – Building the tower → [LINK]
- **EP2** – Designing the PCB in EasyEDA → coming soon
- **EP3** – Assembling the JLCPCB boards → coming soon

## License

[LICENSE]. The music file is not included; use a track you have the rights to.

---

Made by **Yakroo108** · [YouTube](LINK) · [Instructables](https://www.instructables.com/NEONSPIRE-a-Living-Cyberpunk-Tower/)
