<p align="center">
  <img src="docs/media/banner.svg" alt="AgTech: field sensors to farm insight" width="100%">
</p>

<p align="center">
  <a href="https://hacknc22.web.app"><img alt="Live site" src="https://img.shields.io/badge/Live_site-0a0a0a?style=for-the-badge&logo=firebase&logoColor=white"></a>
  <a href="https://hacknc-2022.devpost.com/"><img alt="HackNC 2022" src="https://img.shields.io/badge/HackNC_2022-4B9CD3?style=for-the-badge"></a>
  <img alt="Best Agricultural Innovation" src="https://img.shields.io/badge/Best_Agricultural_Innovation-367C2B?style=for-the-badge">
  <img alt="Best Junior Hackers" src="https://img.shields.io/badge/Best_Junior_Hackers-007CC3?style=for-the-badge">
  <img alt="Arduino" src="https://img.shields.io/badge/Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white">
  <img alt="Raspberry Pi" src="https://img.shields.io/badge/Raspberry_Pi-A22846?style=for-the-badge&logo=raspberrypi&logoColor=white">
  <img alt="Firebase" src="https://img.shields.io/badge/Firebase-DD2C00?style=for-the-badge&logo=firebase&logoColor=white">
</p>

<p align="center">
  <a href="https://hacknc22.web.app">Live site</a> ·
  <a href="#demo">Demo</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#run-it">Run it</a> ·
  <a href="https://devpost.com/software/agtech">Devpost</a>
</p>

AgTech is a small soil and crop monitor. An Arduino reads temperature, humidity, heat index, water level and
nearby objects, a Raspberry Pi forwards the readings to Firebase, and a website presents the project.

## Demo

<!-- VIDEO: replace the link and thumbnail below to change the demo -->
<p align="center">
  <a href="https://youtu.be/g1XvD7fs-p4"><img src="docs/media/video.jpg" alt="Watch the demo on YouTube" width="720"></a>
  <br><sub><a href="https://youtu.be/g1XvD7fs-p4">▶ Watch the demo on YouTube</a></sub>
</p>

## Awards

- **Best Agricultural Innovation Award** (John Deere), HackNC 2022
- **Best Junior Hackers** (Infosys), HackNC 2022

## The hardware

<table>
<tr>
<td width="33%" valign="top"><img src="docs/media/hardware-1.jpg" alt="Arduino with the sensors attached" width="100%"><br><sub>Arduino with the sensors attached</sub></td>
<td width="33%" valign="top"><img src="docs/media/hardware-2.jpg" alt="Ultrasonic sensor" width="100%"><br><sub>Ultrasonic sensor</sub></td>
<td width="33%" valign="top"><img src="docs/media/hardware-3.jpg" alt="Water level and DHT11 sensors" width="100%"><br><sub>Water level and DHT11 sensors</sub></td>
</tr>
</table>

## How it works

```mermaid
flowchart LR
    S[DHT11 · water level · ultrasonic] --> A[Arduino]
    A -- CSV over USB serial --> P[Raspberry Pi]
    P --> F[(Firebase Realtime Database)]
    F --> C[Google Colab charts]
    W[Website on Firebase Hosting] -. links to .-> C
```

The [dashboard page](https://hacknc22.web.app/dashboard.html) links to the
[Colab notebook](https://colab.research.google.com/drive/1wMcKcaA9H38IYqFGS_70bfHcIn-liRiD?usp=sharing) used for the charts.

## Project layout

| Path | What is in it |
|---|---|
| `build/` | The website itself: hand-written HTML, CSS and images, served by Firebase Hosting |
| `data_collection_code/` | Arduino sketch and Raspberry Pi upload script |
| `src/`, `public/` | Create React App starter files and an early page draft, not used by the live site |

## Run it

**Website**

```bash
npx serve build
```

> [!WARNING]
> Do not run `npm run build`. It overwrites `build/`, which holds the website's source.

**Sensors**

1. Install the DHT sensor library in the Arduino IDE and upload `data_collection_code/hacknc22.ino`.
2. On the Raspberry Pi:

```bash
pip install pyserial Pyrebase4
export FIREBASE_API_KEY=your-key
python data_collection_code/ArduinoReceiver.py
```

The script expects the Arduino at `/dev/ttyACM0`. The database addresses in the script are from the hackathon,
so change them to your own Firebase project.

## Known limitations

- The upload script writes the previous reading again when no new serial line has arrived.
- `build/login.html` is an unfinished placeholder and points to a stylesheet path that does not exist.
