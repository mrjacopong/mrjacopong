# Hi, I'm Jacopo ❦

I'm an Italian power electronics engineer. I work at High Performance Engineering (HPE) in Modena, on traction inverters, DC/DC converters and on-board chargers for cars. A lot of it is simulation: will it stay cool enough, how long will the capacitors last? Then I write test plans for the inverters and go to the lab to check. :zap: :racing_car:

I defended my Ph.D. in July 2026, with the University of Bologna and HPE. It was about SiC and GaN in electric cars and how reliable they are ([thesis page](https://amsdottorato.unibo.it/id/eprint/13224/)). I also designed a sensing board for SiC inverters, firmware included. Before that I studied computer and automation engineering at [UNIVPM](https://www.univpm.it) and electric vehicles at [MUNER](https://www.motorvalleyuniversity.com/).

About the rest: I'm quite a nerd, and I like modifying things just for the sake of it and to learn something new.

## What I love doing

- :green_heart: Designing PCBs and writing the firmware that runs on them
- :zap: Playing with power electronics simulations
- :black_nib: Writing in LaTeX (yes, I enjoy it)
- :printer: 3D printing
- :brain: Exploring AI, both in my research and on my own. Now I'm learning which AI tools are actually worth using as an engineer, for work and for my own projects

## My projects

### Power electronics and motors

**[Three_phase_inverter_LTspice](https://github.com/mrjacopong/Three_phase_inverter_LTspice)**: a three-phase inverter with a SiC MOSFET model from Wolfspeed. I made it to understand how the converter works, and it came in handy during my Ph.D. too.

<img src="https://raw.githubusercontent.com/mrjacopong/Three_phase_inverter_LTspice/main/Screenshots/PhaseCurrents.png" alt="Phase currents of the inverter in LTspice" width="420">

LoGaN, the only one here without a repository: a board that keeps GaN transistors switching to see how long they last, designed for up to 1 kV and 1 MHz. I did the schematics, the PCB, the assembly and the tests during my Ph.D. This is the test bench:

<img src="LOGAN_REVB-foto_setup.png" alt="The LoGaN test bench with labels: the board, its microcontroller, the thermal camera, the power supplies and the PC" width="700">

**[SPM_demagnetization](https://github.com/mrjacopong/SPM_demagnetization)**: how much overload current can a motor take before its magnets give up? I simulated 7000 motors and trained a model to predict it.

<img src="https://raw.githubusercontent.com/mrjacopong/SPM_demagnetization/main/LaTeX_source/sections/images/section2/measurment_line.png" alt="Finite element mesh of one of the motors" width="320">

**[syre_tutorial](https://github.com/mrjacopong/syre_tutorial)**: a beginner's guide to designing a synchronous motor with SyR-e. I wrote it as a MATLAB Student Ambassador, and you don't need to be an electric machine expert to follow it.

### Everything else

**[BMS_LTC6813_class](https://github.com/mrjacopong/BMS_LTC6813_class)**: battery monitoring code from my Formula SAE days with the [Polimarche Racing Team](https://www.polimarcheracingteam.com). I worked on the BMS firmware for the team's future electric car and designed some of the boards too.

**[CAN_BMS_Monitory_Example](https://github.com/mrjacopong/CAN_BMS_Monitory_Example)**: a CAN bus guide for beginners, with two Nucleo boards pretending to be a battery pack. Made with Rosario La Rocca. There's [a video](https://youtu.be/j-Kal4BvnG0) of it working.

**[Active_Suspensions_W_Altair](https://github.com/mrjacopong/Active_Suspensions_W_Altair)**: what happens to the comfort of a Fiat 500e if you move the motor into the wheels? Also with Rosario.

## Where I learned what

| | BSc | MSc | PhD | HPE |
|:--|:-:|:-:|:-:|:-:|
| Embedded firmware | x | x | x | |
| PCB design | x | | x | |
| Battery systems (BMS) | x | x | | |
| Electric motor design | | x | x | |
| Motor control | | x | | x |
| Machine learning and data | | x | x | x |
| Power electronics modeling | | x | x | x |
| Thermal modeling | | | x | x |
| SiC / GaN devices | | | x | x |
| Lab testing | x | x | x | x |
| Technical coordination | | | x | x |

BSc includes my years in Formula SAE. PhD includes the boards I designed during my industrial PhD with HPE and the University of Bologna, my time at Aalborg University and as a MATLAB Student Ambassador.

I mostly use C++, Python, MATLAB/Simulink, PLECS, LTspice and KiCad, plus STM32 and Arduino for the embedded side.

## Publications

The ones I wrote, theses included. The list updates itself, and there's also my [Google Scholar](https://scholar.google.com/citations?user=lY1IJLcAAAAJ&hl=en).

<!-- PUBS:START -->
- [New Semiconductor Technology for Automotive Power Applications](https://amsdottorato.unibo.it/id/eprint/13224/). Ph.D. thesis, University of Bologna, 2026
- [Thermal Modeling of SiC Power Module: A CFD-Based Approach for Junction-to-Fluid Resistance Estimate](https://doi.org/10.30420/566541305). PCIM Europe, 2025
- [SiC MOSFETs performance modeling in Simulink Simscape environment](https://doi.org/10.1109/wipda58524.2023.10382195). IEEE Workshop on Wide Bandgap Power Devices and Applications, 2023
- [Application of the Extended Kalman filter for speed sensorless control of PM synchronous machines](https://amslaurea.unibo.it/id/eprint/26837/). Master's thesis, University of Bologna, 2022

<details>
<summary>Papers I helped with (7)</summary>

- [Measurement-based analysis of packaged X-Hall current sensors for automotive applications](https://doi.org/10.1016/j.measurement.2025.119559). Measurement, 2026
- [Mitigation Strategies for Halbach Arrays Demagnetization in Radial-Flux Permanent Magnet Machines](https://doi.org/10.1109/icem68283.2026.11757543). International Conference on Electrical Machines (ICEM), 2026
- [Natural-Sampled PWM for High-Speed Drive Applications with Seamless Transition Between Continuous and Discontinuous Modes in Variable-Frequency VSI Operations](https://doi.org/10.1109/pemc69244.2026.11726107). International Power Electronics and Motion Control Conference (EPE-PEMC), 2026
- [Integrated Hall-Effect Broadband Current Sensor for SiC Traction Inverter](https://doi.org/10.1109/MetroAutomotive64646.2025.11119253). IEEE MetroAutomotive, 2025
- [Investigation into an NFC-Based Monitoring Sensor Node for Electric Motor: Compression Algorithms for Baud-Rate Constraints](https://doi.org/10.1109/MetroAutomotive64646.2025.11119277). IEEE MetroAutomotive, 2025
- [Physics-Guided Domain Alignment for Condition Monitoring of Three-Phase Inverters](https://doi.org/10.1109/ecce58356.2025.11260182). IEEE Energy Conversion Congress and Exposition (ECCE), 2025
- [Multiphysics Thermal Digital Twin of a High Power Density Motor for Automotive Applications](https://doi.org/10.1109/icem60801.2024.10700506). International Conference on Electrical Machines (ICEM), 2024

</details>

<!-- PUBS:END -->

## Outside engineering

I have a little dog called Brick. I love him to bits and I like taking him around with me. :dog:

<img src="BrickMonello.jpeg" alt="Brick, a little crazy dog" width="280">

*Here's Brick playing his favourite sport: begging for food.*

When I was younger I was a basketball referee. I really liked it, and it taught me to stay focused even in very difficult situations. :basketball: :woozy_face:

I also built a website for my father's physiotherapy practice and looked after its online presence.

## About that ❦

The symbol in my profile picture is a fleuron. Old typographers used it to separate paragraphs, or just as decoration. Nearly useless, but beautiful! I keep it there to remind me to leave some room for beauty.

---

If something here is useful to you, or broken, open an issue or write to me on [LinkedIn](https://www.linkedin.com/in/jacopoferretti/). I'm also on [Instagram](https://www.instagram.com/mrjacopong/).
