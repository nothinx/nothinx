<div align="center">

# Hi, I'm Amadeo Wisesa 👋

**Embedded systems & robotics engineer · Indonesia**

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1200&color=2F81F7&center=true&vCenter=true&width=620&lines=Firmware+from+the+register+up;Hexapods%2C+autonomous+cars+%26+balancing+robots;13+Indonesian-API+Arduino+libraries;Vision+on+the+edge%3A+YOLO+%2B+STM32+%2B+Jetson)](https://github.com/nothinx)

[![Email](https://img.shields.io/badge/Email-wisesaamadeo%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:wisesaamadeo@gmail.com)
![Location](https://img.shields.io/badge/Based_in-Indonesia-red?style=flat-square)
![FTEK UKSW](https://img.shields.io/badge/FTEK-UKSW-004a99?style=flat-square)
![Profile views](https://komarev.com/ghpvc/?username=nothinx&style=flat-square&color=2F81F7&label=Profile+views)

</div>

I build the whole stack of a machine that has to work in the real world: the firmware on the
microcontroller, the control loops, the vision pipeline, and the desktop or web app that people
actually use. I also teach introductory programming at the Faculty of Electronics and Computer
Engineering (FTEK), Universitas Kristen Satya Wacana.

- 🦿 Building legged robots for the Indonesian national robotics contest (KRSRI)
- 📚 Maintaining 13 Arduino libraries with an Indonesian API, published in the Arduino Library Manager
- 🔋 Mixing computer vision with electrical measurements for battery and seed quality grading
- 🧪 By day, writing software for vehicle roadworthiness test equipment (brake, side-slip and speedometer testers, in private repos)

---

### 🤖 Robotics

| Project | What it does | Stack |
| :--- | :--- | :--- |
| [**legacy-2026**](https://github.com/nothinx/legacy-2026) | Hexapod for KRSRI: full firmware refactor with tripod gait + yaw, clean inverse kinematics, non-blocking 6× ToF lidar, gripper arm and a closed-loop mission state machine | C++ · Teensy 4.1 · Raspberry Pi 5 · YOLO |
| [**mobil-mobilan**](https://github.com/nothinx/mobil-mobilan) | 1:10 Ackermann car for the KSTI 2026 Mini Autonomous Vehicle contest: camera → bird's-eye view, lane and obstacle detection, autopilot, Gazebo simulation | Python · ROS 2 Humble · Jetson Orin Nano · OpenCV |
| [**mekatro-robot-balancing**](https://github.com/nothinx/mekatro-robot-balancing) | Design assignment for a PID self-balancing robot, with an offline 3D browser simulation of the physics, motor, sensor and firmware | JavaScript · Three.js · PID |
| [**robot-gudang**](https://github.com/nothinx/robot-gudang) | Autonomous warehouse robot that plans its pick order and finds optimal paths with A\*, shown in a real-time simulation | Python · pygame-ce |

### 📚 Arduino libraries in Indonesian

A family of small, non-blocking libraries for students, makers and robot-contest teams. No `delay()`,
no `malloc`, no `String`; logic is unit-tested on PC, compiled on 7 boards in CI (Uno, Mega, ESP32,
ESP32-C3, ESP32-S3, STM32 Black Pill, Blue Pill), and benchmarked against popular libraries on a
cycle-accurate ATmega328P simulator. Catalog: [**library-arduino**](https://github.com/nothinx/library-arduino).

| Sensors & robots | Signal processing | Input, timing & text |
| :--- | :--- | :--- |
| [TimbanganHX711](https://github.com/nothinx/TimbanganHX711) · load-cell scale | [FilterSensor](https://github.com/nothinx/FilterSensor) · median, EMA, Kalman | [TombolPintar](https://github.com/nothinx/TombolPintar) · button clicks & long press |
| [ArahMPU6050](https://github.com/nothinx/ArahMPU6050) · robot heading from IMU | [KalibrasiSensor](https://github.com/nothinx/KalibrasiSensor) · calibration tables | [TanpaDelay](https://github.com/nothinx/TanpaDelay) · drift-free timers |
| [PosisiRobot](https://github.com/nothinx/PosisiRobot) · encoder odometry | [KontrolPID](https://github.com/nothinx/KontrolPID) · PID with anti-windup | [AlurProgram](https://github.com/nothinx/AlurProgram) · tiny state machine |
| | [LogikaFuzzy](https://github.com/nothinx/LogikaFuzzy) · Mamdani & Sugeno | [PerintahSerial](https://github.com/nothinx/PerintahSerial) · serial commands |
| | | [SandiMorse](https://github.com/nothinx/SandiMorse) · Morse code |
| | | [Terbilang](https://github.com/nothinx/Terbilang) · numbers to words |

### 👁️ Vision, AI & data

| Project | What it does | Stack |
| :--- | :--- | :--- |
| [**RECELL-AI**](https://github.com/nothinx/RECELL-AI) | Second-life battery grading for KIWIE 2026: visual inspection plus electrochemical time series and state-of-health regression, with an industrial HMI | Python · YOLOv8 · XGBoost · STM32F411 · PyQt5 |
| [**melhyb-vision**](https://github.com/nothinx/melhyb-vision) | Seed quality scoring from images that keeps measured values apart from model estimates, and hides any number it can't justify | Python · computer vision |
| [**web-based-emisi-carbon**](https://github.com/nothinx/web-based-emisi-carbon) | Research-grade CO₂e calculator with traceable factors, uncertainty estimates and Indonesian emission factors ([live demo](https://nothinx.github.io/web-based-emisi-carbon/)) | FastAPI · React · TypeScript |

### 🛠️ Tools & side projects

- [**naskah-id**](https://github.com/nothinx/naskah-id): an AI agent skill for writing and editing Indonesian academic papers and theses to EYD V and KBBI
- [**cetar**](https://github.com/nothinx/cetar): a physics-based whip overlay for Windows. Hold the middle mouse button and crack it at any window
- [**suno-prompt-generator**](https://github.com/nothinx/suno-prompt-generator): turns a YouTube reference and a poem into ready-to-paste Suno prompts ([try it](https://nothinx.github.io/suno-prompt-generator/))
- [**sensor-dashboard-concepts**](https://github.com/nothinx/sensor-dashboard-concepts): 15 sensor-monitoring dashboard concepts for a client ([preview](https://sensor-dashboard-concepts.vercel.app))

### 🎓 Teaching

- [**Pengajaran-Program-Deo**](https://github.com/nothinx/Pengajaran-Program-Deo): course material for introductory C++ at FTEK UKSW
- [**topik-2-mekatro**](https://github.com/nothinx/topik-2-mekatro): lab module for HC-SR04 and IR sensors on the STM32F411 Black Pill
- [**digital-ruler**](https://github.com/nothinx/digital-ruler) and [**smarthome-iot**](https://github.com/nothinx/smarthome-iot): 10-unit ESP32 + MQTT workshop kits

---

### 🧰 Toolbox

<p align="left">
  <img src="https://skillicons.dev/icons?i=c,cpp,arduino,python,cs,ts,js&theme=dark" alt="Languages" />
  <br/>
  <img src="https://skillicons.dev/icons?i=opencv,sklearn,qt,dotnet,fastapi,react,flutter&theme=dark" alt="Frameworks" />
  <br/>
  <img src="https://skillicons.dev/icons?i=raspberrypi,ros,linux,git,cmake,docker,githubactions&theme=dark" alt="Platforms and tools" />
</p>

![STM32](https://img.shields.io/badge/STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Teensy](https://img.shields.io/badge/Teensy_4.1-555?style=flat-square)
![Jetson](https://img.shields.io/badge/Jetson_Orin_Nano-76B900?style=flat-square&logo=nvidia&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLO-111F68?style=flat-square)
![XGBoost](https://img.shields.io/badge/XGBoost-EB6E4B?style=flat-square)

### 📈 Activity

<div align="center">

[![GitHub streak](https://streak-stats.demolab.com/?user=nothinx&theme=github-dark-blue&hide_border=true)](https://github.com/nothinx)

</div>

---

<div align="center">

Got a robot, an instrument or a sensor that needs firmware? [Send me an email](mailto:wisesaamadeo@gmail.com).

</div>
