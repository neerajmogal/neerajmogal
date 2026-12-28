# Neeraj Sanjay Mogal

I have an M.Sc. in Commercial Vehicle Technology from RPTU Kaiserslautern-Landau. My work has included actuator modelling and simulation of faults in low-voltage DC systems. I'm interested in automotive electrification, especially how battery supervision and converter control respond to faults.

## Featured project · CrossDomain SIL PowerBench

PowerBench is my independent research prototype for testing how battery management decisions affect a simulated bidirectional DC-DC converter. The Python reference couples a one-RC battery model and state-of-charge estimator with a directional battery supervisor and current PI controller. The frozen-driver example shows a fault diagnostic while about 3 A still flows in the simulation.

The v0.9.0 package passed 44 Python tests. The host-compiled C17 supervisor matched the reference across 65 cases and 653 observations. The supervisor is the compiled software-in-the-loop (SIL) boundary. The plant, estimator, controller and driver model run in Python. Earlier MATLAB and Simulink/Simscape studies are documented separately.

The project also compares a battery model with published cell measurements. The independent Samsung UDDS voltage prediction failed its acceptance criteria. The verification applies to simulation and host software execution. ECU timing and physical current interruption require separate evidence. The project used substantial AI assistance for implementation, testing, analysis and documentation.

[Repository](https://github.com/neerajmogal/CrossDomain-SIL-PowerBench) · [v0.9.0 prerelease](https://github.com/neerajmogal/CrossDomain-SIL-PowerBench/releases/tag/v0.9.0) · [Run the Python demo](https://github.com/neerajmogal/CrossDomain-SIL-PowerBench#quick-start)

## Research and engineering experience

- **Independent research, 2026.** I extended my master's work on fault detection and isolation in a two-source low-voltage DC microgrid into a co-authored PCIM Europe paper. The study used MATLAB/Simulink simulation and machine-learning classifiers trained on features from DC-link capacitor currents.
- **Student assistant, RPTU Kaiserslautern-Landau, 2024–2025.** I built virtual product models and programmed component behaviour in Unity with C#. In an earlier role, I processed tribology measurements with MATLAB and LabVIEW.
- **Engineering intern, ZF Friedrichshafen AG, 2023.** I worked on electromechanical actuators for steer-by-wire concepts. I used ANSYS Maxwell for electromagnetic modelling and MATLAB/Simulink for system-level simulation.

N. S. Mogal, E. Asadi Khoshouie, R. Alamian and S. Götz, “Physics-Guided Machine Learning for Fault Protection in Meshed LVDC Microgrids,” PCIM Europe 2026. Poster presentation. DOI: [10.30420/566716491](https://doi.org/10.30420/566716491) · [IEEE Xplore](https://ieeexplore.ieee.org/document/11770901)

## Education

- **M.Sc. Commercial Vehicle Technology, 2021–2025.** RPTU Kaiserslautern-Landau, Germany. My thesis covered fault detection and isolation in a simulated low-voltage DC microgrid.
- **B.Tech Mechatronics Engineering, 2016–2020.** Ajeenkya DY Patil University, Pune, India.

## Engineering tools

- **Modelling:** MATLAB, Simulink and ANSYS Maxwell.
- **Software in PowerBench:** Python for simulation and test harnesses, and C17 for the host-compiled battery supervisor.
- **Other project work:** C# in Unity, LabVIEW, and C/C++ on Arduino.

## Professional links

[LinkedIn](https://www.linkedin.com/in/neeraj-mogal-290696207/)
