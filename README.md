# 📡 WiFi Motion Radar (Test Project)

![Status](https://img.shields.io/badge/status-test%20project-orange)
![ESP32-S3](https://img.shields.io/badge/ESP32--S3-N16R8-blue?logo=espressif&logoColor=white)
![ESP32-C5](https://img.shields.io/badge/ESP32--C5-WiFi%206-purple?logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-IDE-00979D?logo=arduino&logoColor=white)

A hands-on test project to explore WiFi sensing. The goal was to see
whether two ESP32 boards could detect people moving around a house using
only the WiFi signals already in the air, without any extra sensors, and
show the results on a live radar page on my phone.

🤖 The radar page was built with a little help from Claude.

<p align="center">
  <img src="assets/radar_live.jpg" width="320" alt="Live radar">
  <br><em>First live test on my phone (earlier colours)</em>
</p>

## 🏠 Setup

The two boards sat in two corners of the house, connected to an isolated
guest WiFi network. I calibrated from one room, and the boards still
picked up movement across the house, even through walls.

## ⚙️ How it works

When a person moves, the WiFi signal between the router and the boards
changes slightly. Each board reads this using WiFi CSI (Channel State
Information), learns what the quiet house looks like, and then watches
for changes.

The boards share their readings with each other directly over ESP-NOW,
and the S3 hosts a live radar page that I open on my phone.

## 🎨 Radar colours

- 🔵 **Blue dot:** ESP32-S3 (hub)
- 🟣 **Purple dot:** ESP32-C5 (node)
- 🔴 **Red dot:** motion NEAR a board (about 0 to 1.5 m)
- 🟡 **Yellow dot:** motion at MID range (about 1.5 to 3.5 m)
- 🟢 **Green dot:** motion FAR from a board (3.5 m or more)

**Distance is estimated from how strong the movement looks. It is not an
exact measurement.**

<table>
  <tr>
    <td align="center" valign="top">
      <img src="assets/Nomotion.jpeg" width="300" alt="All clear"><br>
      <em>All clear</em>
    </td>
    <td align="center" valign="top">
      <img src="assets/Motion.jpeg" width="300" alt="Motion near S3"><br>
      <em>Motion near the S3</em>
    </td>
    <td align="center" valign="top">
      <img src="assets/c5.jpeg" width="300" alt="Motion near C5"><br>
      <em>Motion near the C5, with controls</em>
    </td>
  </tr>
</table>

## 🛠️ Technology used

- 🔌 **ESP32-S3 (N16R8):** hub, motion sensing, web server, own access point
- 📶 **ESP32-C5:** dual-band WiFi 6 node, running on 2.4 GHz
- 🌊 **WiFi CSI:** Channel State Information from the router's signal
- 📈 **Motion score:** with empty-room calibration
- 🔗 **ESP-NOW:** direct board-to-board messages
- 🖥️ **HTML5 Canvas:** radar page served from the ESP32
- 💻 **Arduino IDE** with the ESP32 Arduino Core

## 📊 First results

- ✅ About 50 readings per second per board
- ✅ Readings stayed flat when nobody was moving
- ✅ Clear jumps as soon as someone walked around the house

## 💡 What I learned

- My guest Wi-Fi network had client isolation enabled, preventing direct IP communication between connected devices. I used ESP-NOW for direct board-to-board communication.
- Board placement matters: the S3 had a weaker signal (-70 dBm) and
  reacted much less than the C5 (-55 dBm)

## ⚠️ Limitations

- Detects motion, not exact position or number of people
- Distance colours are rough estimates
- Needs recalibrating after moving boards or furniture

## 🚀 Next steps

- 🎯 **HLK-LD2450** 24 GHz mmWave radar to track up to 3 people with X/Y positions
- 🧍 **DFRobot C4002** to detect people sitting or standing still

## 🔒 Privacy note

For learning and use in my own home only. Runs on a local guest network
with no cloud and no stored data.

## 🙏 Credits and inspiration

WiFi sensing is an established technique. This test project was inspired by:

- [Espressif ESP-CSI](https://github.com/espressif/esp-csi): official WiFi CSI toolkit for ESP32
- [ESPectre](https://github.com/francescopace/espectre): WiFi CSI motion detection for Home Assistant
- [RuView](https://github.com/ruvnet/RuView): WiFi sensing with ESP32 nodes
