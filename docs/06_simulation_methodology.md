# 6. EV Simulation Methodology Using MATLAB/Simulink

## 6.1 Introduction

This chapter describes the simulation methodology for evaluating the performance of an electric vehicle PMSM motor and Lithium-ion battery under the Kathmandu Valley localized driving cycle.

The simulation will be developed using MATLAB/Simulink.

The model will integrate the driving cycle, vehicle dynamics, PMSM motor, motor drive system, and Lithium-ion battery to investigate the electrical and mechanical performance of the electric vehicle.

## 6.2 Simulation Objectives

The main objectives of the simulation are:

1. To develop a simulation model of the electric vehicle powertrain.
2. To use the Kathmandu Valley driving cycle as the vehicle speed reference.
3. To determine the required motor torque and speed under the selected driving conditions.
4. To investigate PMSM motor performance.
5. To analyze Lithium-ion battery voltage, current, and SOC.
6. To evaluate the electrical energy consumption of the vehicle.
7. To study the relationship between driving conditions and EV powertrain performance.

## 6.3 Overall Simulation Architecture

The proposed simulation system consists of the following major subsystems:

1. Localized driving cycle input.
2. Vehicle dynamics model.
3. PMSM motor model.
4. Motor controller and inverter.
5. Lithium-ion battery model.
6. Performance monitoring and data analysis.
<img width="918" height="499" alt="image" src="https://github.com/user-attachments/assets/fca9db77-9551-42da-beac-35930d0ba509" />


The driving cycle provides the reference vehicle speed. The vehicle dynamics model determines the required tractive force and corresponding motor torque.

The motor drive system controls the PMSM according to the required operating conditions, while the battery supplies the necessary electrical power.

## 6.4 Kathmandu Valley Driving Cycle Input

The processed GPS data will be converted into a speed-versus-time profile.

The resulting driving cycle will be imported into MATLAB/Simulink as the reference vehicle speed.

The speed profile will represent the selected driving conditions in Kathmandu Valley.

The driving cycle input will be used to calculate the vehicle's operating requirements throughout the simulation.

## 6.5 Vehicle Dynamics Model

The vehicle dynamics model determines the tractive force required to follow the reference driving cycle.

The total tractive force can be expressed as:

\[
F_t=F_{rr}+F_{ad}+F_g+F_a
\]

Where:

- \(F_t\) = Total tractive force (N)
- \(F_{rr}\) = Rolling resistance force (N)
- \(F_{ad}\) = Aerodynamic drag force (N)
- \(F_g\) = Grade resistance force (N)
- \(F_a\) = Acceleration force (N)

The individual forces can be calculated using:

### Rolling Resistance

\[
F_{rr}=C_{rr}mg\cos\theta
\]

### Aerodynamic Drag

\[
F_{ad}=\frac{1}{2}\rho C_dAv^2
\]

### Grade Resistance

\[
F_g=mg\sin\theta
\]

### Acceleration Force

\[
F_a=ma
\]

Where:

- \(m\) = Vehicle mass (kg)
- \(g\) = Gravitational acceleration (m/s²)
- \(C_{rr}\) = Rolling resistance coefficient
- \(\rho\) = Air density (kg/m³)
- \(C_d\) = Aerodynamic drag coefficient
- \(A\) = Frontal area (m²)
- \(v\) = Vehicle speed (m/s)
- \(a\) = Vehicle acceleration (m/s²)
- \(\theta\) = Road gradient angle

The required wheel torque is:

\[
T_w=F_t r_w
\]

Where \(r_w\) is the effective wheel radius.

The corresponding wheel mechanical power is:

\[
P_w=F_tv
\]

The motor torque requirement will be determined by considering the transmission ratio and drivetrain efficiency.

## 6.6 PMSM Motor Model

The PMSM model will be developed using the mathematical equations described in Chapter 4.

The model will represent the electrical and mechanical behavior of the motor.

The motor simulation will be used to investigate:

- Motor speed.
- Electromagnetic torque.
- Stator current.
- Electrical input power.
- Mechanical output power.
- Motor efficiency.

The actual motor parameters will be obtained from the selected motor specifications.

## 6.7 Motor Drive and Control System

A suitable motor drive and control system will be implemented to regulate the PMSM motor operation.

The drive system may include:

- Three-phase inverter.
- PWM generation.
- Rotor position or speed feedback.
- Current control.
- Speed control.
- Torque reference generation.

Field-oriented control (FOC) may be considered for controlling the PMSM motor.

The final control architecture will depend on the selected motor model and available Simulink components.

## 6.8 Lithium-Ion Battery Model

The Lithium-ion battery model will be developed using the equivalent circuit approach described in Chapter 5.

The battery will supply electrical power to the motor drive system.

Battery performance will be evaluated through:

- Terminal voltage.
- Battery current.
- State of Charge.
- Battery power.
- Energy consumption.

The battery parameters will be selected according to the available battery specifications.

## 6.9 Simulation Procedure

The proposed simulation procedure consists of the following steps:

1. Import the processed Kathmandu Valley driving cycle into MATLAB.
2. Prepare the vehicle dynamics model.
3. Calculate the required tractive force and wheel torque.
4. Determine the corresponding PMSM motor operating requirements.
5. Develop the PMSM motor and drive model.
6. Develop the Lithium-ion battery model.
7. Integrate the powertrain subsystems.
8. Configure the simulation parameters and initial conditions.
9. Run the simulation using the localized driving cycle.
10. Record and analyze the simulation outputs.

## 6.10 Performance Evaluation

The simulation results will be evaluated using the following parameters:

| Component | Performance parameter |
|---|---|
| Driving cycle | Vehicle speed and acceleration |
| Vehicle dynamics | Tractive force and wheel torque |
| PMSM motor | Speed, torque, current and efficiency |
| Battery | Voltage, current and SOC |
| EV system | Power demand and energy consumption |

## 6.11 Simulation Tools

The main software environment for the project will be MATLAB/Simulink.

MATLAB will be used for data processing, calculations, plotting, and analysis.

Simulink will be used to develop and integrate the mathematical models of the EV powertrain.

Additional toolboxes and simulation blocks will be selected according to their availability and suitability.

## 6.12 Expected Outcomes

The simulation is expected to provide:

1. A MATLAB/Simulink model of the EV powertrain.
2. Motor operating characteristics under the localized driving cycle.
3. Battery electrical performance under different driving conditions.
4. Battery SOC variation during vehicle operation.
5. Energy consumption over the selected driving cycle.
6. An understanding of the relationship between localized driving conditions and EV performance.

## 6.13 Conclusion

The proposed simulation methodology provides a framework for evaluating EV motor and battery performance under a Kathmandu Valley localized driving cycle.

The integration of the driving cycle, vehicle dynamics, PMSM motor, motor drive, and Lithium-ion battery models will allow the investigation of the overall electric vehicle powertrain behavior.
