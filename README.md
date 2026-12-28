# Neeraj Mogal

I have an M.Sc. in Commercial Vehicle Technology from RPTU Kaiserslautern-Landau. My electrical engineering coursework covered control and electric and hybrid vehicles. I use modelling and simulation to study electrical faults. My current interests are power electronics and software verification for automotive electrification, especially battery management and converter control.

## Featured engineering project

### CrossDomain SIL PowerBench · Battery management and power electronics verification

This independent research prototype tests how a battery management system (BMS) and a bidirectional DC-DC converter respond to faults. The Python reference couples a battery equivalent circuit and coulomb-counting state-of-charge estimate to a seven-state directional BMS and a PI current controller. In the frozen-driver scenario, the diagnostic appears while about 3 A still flows in the model. The system detects the fault, but the modeled driver stays enabled and current continues.

The release passed **44 Python tests**. The portable C17 supervisor was the component compiled for host software-in-the-loop (SIL) testing. Its decisions matched the reference across **65 cases and 653 observations**. The rest of the public loop runs in Python. Earlier MATLAB numerical checks and Simulink model-in-the-loop tests are documented separately from the Simscape Electrical studies of PWM and switching behavior.

Battery characterization used published cell measurements. The independent Samsung UDDS voltage prediction failed its acceptance criteria. Verification covers simulation and host software behavior. ECU timing and physical current interruption require separate evidence. I used AI assistance for implementation, analysis, testing and documentation. [Battery data and references](https://github.com/neerajmogal/CrossDomain-SIL-PowerBench/blob/main/docs/data-and-references.md)

[Repository](https://github.com/neerajmogal/CrossDomain-SIL-PowerBench) · [v0.9.0 prerelease](https://github.com/neerajmogal/CrossDomain-SIL-PowerBench/releases/tag/v0.9.0) · [Python quick start](https://github.com/neerajmogal/CrossDomain-SIL-PowerBench#quick-start) · [Verification](https://github.com/neerajmogal/CrossDomain-SIL-PowerBench/blob/main/docs/verification.md)

## Research and publications

[Physics-Guided Machine Learning for Fault Protection in Meshed LVDC Microgrids](https://ieeexplore.ieee.org/document/11770901) · PCIM Europe 2026, co-authored paper and poster.

This work grew out of my master's research on fault detection and isolation in a two-source low-voltage DC microgrid. I modelled the network in MATLAB/Simulink and used features from simulated DC-link capacitor currents to train MATLAB classifiers for fault detection, location and severity. [Proceedings record on IEEE Xplore](https://ieeexplore.ieee.org/document/11770901)

## Engineering and research experience

- **Independent research, 2026.** I extended the master's microgrid study into the co-authored PCIM paper with my collaborators.
- **Student assistant, RPTU Kaiserslautern-Landau, 2024–2025.** I programmed virtual product behavior in Unity with C#. In an earlier role, I processed tribology measurements with MATLAB and LabVIEW.
- **Engineering intern, ZF Friedrichshafen AG, 2023.** I worked on electromechanical actuator concepts for steer-by-wire and supported measurement and test work. I used ANSYS Maxwell for electromagnetic modelling and MATLAB/Simulink for system-level simulation.

## Engineering tools and technologies

- **Modelling and simulation.** MATLAB and Simulink in research and internship work. ANSYS Maxwell for actuator modelling. Simscape Electrical for the separate PowerBench switching study.
- **Programming and measurement.** Python and C17 in PowerBench. C# in virtual product development. C/C++ on Arduino in undergraduate work. MATLAB and LabVIEW for academic measurement analysis.
- **Development and verification.** Git and automated tests in PowerBench, with documented model-in-the-loop and host software-in-the-loop evidence.

## Education

- **M.Sc. Commercial Vehicle Technology, 2021–2025.** RPTU Kaiserslautern-Landau, Germany.
- **B.Tech Mechatronics Engineering, 2016–2020.** Ajeenkya DY Patil University, India.

## Professional links

[LinkedIn](https://www.linkedin.com/in/neeraj-mogal-290696207/) · [PCIM Europe 2026 paper](https://ieeexplore.ieee.org/document/11770901) · [CrossDomain SIL PowerBench](https://github.com/neerajmogal/CrossDomain-SIL-PowerBench)
