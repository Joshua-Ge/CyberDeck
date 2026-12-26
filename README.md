# 🖥️ Cyberdeck

> A small, portable Linux computer built to be a faster, more capable replacement for a graphics calculator.

**Status:** working prototype. The Raspberry Pi 4B boots from a SATA SSD, drives a 5″ touchscreen and runs Python 3.13.5. It is still mains-powered, with no enclosure or built-in keyboard yet.

![Raspberry Pi 4B mounted to the back of the display](images/pi-mounted.jpg)

---

## 🎯 Why build it

My graphics calculator is slow, awkward to type on and limited to what its manufacturer allows. I wanted something handheld with a proper keyboard that runs my own maths code.

I also wanted to learn something new. I already had programming and maths experience, so the challenge here was hardware: compatibility, operating system setup and physical assembly.

**Minimum viable product:** boot Linux, accept keyboard input and display output. Everything beyond that is a bonus.

---

## 🧩 Hardware

| Part | Role | Notes |
| :--- | :--- | :--- |
| Raspberry Pi 4B (8 GB) | Main board | Already owned |
| 5″ DSI capacitive touchscreen | Display and touch input | Mounted directly behind the Pi |
| 128 GB SATA SSD | Primary storage | Connected by USB 3.0 to SATA cable |
| microSD card | First boot | Source for cloning to the SSD |
| USB-C mains supply | Power | Battery planned |

![Components laid out before assembly](images/components.jpg)

---

## 🧠 Design decisions

**Board.** A Pi 5 is clearly faster, and boards such as the Orange Pi 5 and Rock 5B offer more performance and native NVMe. I stayed with the Pi 4B because I already owned it, its software and community support are excellent, and it is enough for maths work.

**Storage.** microSD cards wear out quickly under constant writes. NVMe would be bottlenecked by the Pi 4B’s USB 3.0 port, and a hard drive has moving parts. A SATA SSD was the practical choice.

**Operating system.** I originally planned on Fedora ARM. The working build runs **Raspberry Pi OS**, which is what booted successfully while I was troubleshooting.

**Enclosure.** Designing a 3D-printed case meant learning CAD, which would have pulled focus from the hardware. The plan is to repurpose a thrift-store case.

![Early layout sketches](images/sketch.jpg)

---

## 🔧 Build log

### 1. Assembly

Brass inserts went into the back of the display, the DSI ribbon cable connected the two boards, and the Pi was screwed down on top. The SSD plugs into a USB 3.0 port.

| Mounting hardware | SSD connected |
| :---: | :---: |
| ![Brass inserts fitted](images/brass-inserts.jpg) | ![SSD on USB 3.0](images/ssd-usb3.jpg) |

### 2. The card that would not boot

The Pi repeatedly failed to open the boot partition on a card flashed with balenaEtcher. Changing the flashing tool to Raspberry Pi Imager did not fix it, and neither did changing the OS alone. It booted once I used Imager to write Raspberry Pi OS **with Wi-Fi, username and password preconfigured**.

![Boot error, device identifiers redacted](images/boot-error.jpg)

### 3. First boot

I tested on an external monitor over micro-HDMI first, so that only one thing was unproven at a time, then moved to the 5″ screen.

| External monitor | 5″ touchscreen |
| :---: | :---: |
| ![First boot](images/first-boot.jpg) | ![Touchscreen working](images/touchscreen.jpg) |

### 4. Moving to the SSD

I cloned the card to the SSD with **Accessories → SD Card Copier**.

![Copy in progress](images/sd-to-ssd-copy.jpg)

### 5. Fixing the SSD boot freeze

Booting from the SSD froze while loading the desktop. This is a known problem with some USB to SATA adapters under heavy read/write activity, fixed by telling the kernel not to use UAS for that device.

![Boot freeze](images/boot-freeze.jpg)

1. Find the adapter’s USB ID with `lsusb` (mine was `7825:a2a4`).
2. Find the SSD’s boot partition with `lsblk` (mine was the 512 MB `sda1`).
3. Mount it and open `cmdline.txt`:
   ```bash
   sudo mkdir -p /mnt/ssd-boot
   sudo mount /dev/sda1 /mnt/ssd-boot
   sudo nano /mnt/ssd-boot/cmdline.txt
   ```
4. Add this to the existing line (the file must stay on one line):
   ```
   usb-storage.quirks=7825:a2a4:u
   ```
5. Unmount and reboot.
   ```bash
   sudo umount /mnt/ssd-boot
   sudo reboot
   ```

| Finding the device | Adding the quirk |
| :---: | :---: |
| ![lsusb and lsblk output](images/lsusb-lsblk.jpg) | ![Editing cmdline.txt](images/storage-quirk.jpg) |

### 6. Working system

After a full system update, the deck runs from the SSD with Python 3.13.5.

![Python version check](images/python-version.jpg)

---

## 🦀 Software

The maths engine is [math-lib](https://github.com/Joshua-Ge/math-lib), written in Rust and exposed to Python with PyO3 and maturin. It covers matrices, complex numbers, 2D vectors and some physics formulas (F = ma, Ohm’s law, Snell’s law), so Python calls compiled code for the heavy work.

---

## 💡 What I learned

- Check that parts are designed to work together before buying, especially on ARM.
- Change one variable at a time when debugging.
- A boot failure can come from the image, its configuration or the storage adapter, and each needs a different test.
