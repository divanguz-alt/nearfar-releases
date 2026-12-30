<p align="center"><img src="images/icon.svg" width="112" alt="Nearfar icon"></p>
<h1 align="center">Nearfar</h1>
<p align="center">Everything around your phone, from the ground under your feet to satellites in orbit.</p>
<p align="center"><a href="https://github.com/divanguz-alt/nearfar-releases/releases/latest"><b>Download the latest APK</b></a><br>Android 8.0 or newer, 64-bit ARM</p>

<p align="center">
  <img src="images/home.png" width="24%" alt="Home screen: eight circles around a white dot, from Moho to Yuri">
  <img src="images/amelia.png" width="24%" alt="Amelia: aircraft within 50 km of London">
  <img src="images/yuri.png" width="24%" alt="Yuri: globe with the current position">
  <img src="images/gauss.png" width="24%" alt="Gauss: magnetic field dial">
</p>

You are the white dot. Each circle around it is one function, and the farther out it is, the
farther away the things it listens to.

## Tap the white dot

It reads all eight functions at once, from the ground to orbit, and turns them into a print of
the place you are in. Each ring has its own hand: one arrow is one aircraft, one dot is one
Bluetooth device, filled outer dots are the satellites in use, and louder places have longer
strokes. Save places, compare two of them, or share the print as a picture.
Location and Wi-Fi name stay off the picture unless you switch them on.

<p align="center">
  <img src="images/reading.png" width="24%" alt="Reading: circles light up one by one with their values">
  <img src="images/print.png" width="24%" alt="Print of a place with eight rings and the values below it">
  <img src="images/compare.png" width="24%" alt="Compare: prints of two places and their differences">
</p>

## Eight functions

Each is named after a person: Andrija Mohorovičić, Carl Friedrich Gauss, Alexander Graham Bell,
Harald Bluetooth, Hedy Lamarr, Guglielmo Marconi, Amelia Earhart and Yuri Gagarin.

| | Reads | Reach | What it is for |
|---|---|---|---|
| **Moho** | Vibration | under your feet | Shaking and its rhythm, recording to CSV, recent earthquakes |
| **Gauss** | Magnetic field | 10 cm | Field strength, metal finder with a mark where the sensor sits, compass |
| **Bell** | Sound level | the room | Loudness in dB(A) or dB(C), spectrum, history |
| **Harald** | Bluetooth | 10 m | Devices nearby and roughly how far, unknown tags |
| **Hedy** | Wi-Fi | 30 m | Channels as a dial or a graph, networks, signal as you walk, devices on your network |
| **Marconi** | Mobile network | 2 km | Signal, band and cells around you |
| **Amelia** | Aircraft | 50 km | Live radar, airport board, logbook, point the phone at a plane |
| **Yuri** | Satellites | 20 200 km | Globe, satellites in view, position and accuracy |

<p align="center">
  <img src="images/bell.png" width="24%" alt="Bell: sound level dial">
  <img src="images/hedy.png" width="24%" alt="Hedy: Wi-Fi channel graph">
  <img src="images/marconi.png" width="24%" alt="Marconi: mobile signal dial">
</p>

## Three looks

Settings has a picture of each. The choice changes all eight functions at once.

<p align="center">
  <img src="images/look-lines.png" width="24%" alt="Lines: large numbers and thin lines">
  <img src="images/look-arcs.png" width="24%" alt="Arcs: data on the rings of the start screen">
  <img src="images/look-rulers.png" width="24%" alt="Rulers: numbers on their own scales">
</p>

**Lines** has large numbers and thin lines, **Arcs** puts the data on the rings of the start
screen, and **Rulers** shows the main numbers on scales.

Functions you don't need can be hidden, and the home screen can show tiles instead of circles.

## Install

1. Download `nearfar-X.Y.Z.apk` from [Releases](https://github.com/divanguz-alt/nearfar-releases/releases/latest) on the phone and open it.
2. Android asks once whether your browser may install apps. Allow it.
3. Later versions are offered inside the app. You can also check in Settings.

## Permissions

Each one is asked for only when you open a function that needs it, and the rest work without it.

- **Location**: Yuri, Amelia, Hedy and Marconi. Android ties Wi-Fi and cell lists to it.
- **Microphone**: Bell. It measures loudness; no sound is recorded or saved.
- **Nearby devices**: Harald.
- **Local network**: the device list in Hedy, on Android 17 and later.

Hedy looks for devices on your Wi-Fi only when you press the button, and the list stays on the phone.

Amelia sends your position to its aircraft data source to get the traffic around you. You can
pick a city instead in its settings.

## Good to know

Phone sensors are not laboratory instruments. Bell can be calibrated against a known meter, and
Bluetooth distances are estimates.

The screenshots were taken on an Android emulator placed in London (the comparison also
uses a quiet spot elsewhere), so some sensor values are
the emulator's own. The aircraft are real; the photo of the selected one is left out.
Map data © OpenStreetMap contributors.

<details><summary>Check the signature</summary>

Every release is signed with the same key and comes with a `.sha256` file. Certificate SHA-256:

`54:85:D7:A8:D0:B3:58:09:4F:B3:B9:6F:A2:3C:24:5B:90:DC:03:C7:78:75:04:8D:B7:46:69:01:9A:74:8B:E5`
</details>

## Licence

Nearfar is proprietary software, © 2026 divanguz-alt, all rights reserved (see [LICENSE](LICENSE)).
This repository holds the releases only. Third-party components are listed in the app under
Settings → Licences and attributions.
