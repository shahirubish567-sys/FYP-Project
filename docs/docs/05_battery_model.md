# 5. Lithium-Ion Battery Modelling and Performance Evaluation

## 5.1 Introduction

Lithium-ion batteries are widely used in electric vehicles because of their high energy density, relatively high power capability, rechargeable characteristics, and suitable cycle life.

The battery is an important component of an electric vehicle because it stores electrical energy and supplies power to the electric motor through the power electronic drive system.

In this project, a Lithium-ion battery model will be developed in MATLAB/Simulink to investigate battery performance under the Kathmandu Valley localized driving cycle.

## 5.2 Working Principle of Lithium-Ion Battery

A Lithium-ion battery operates through the movement of lithium ions between the positive and negative electrodes during charging and discharging.

During discharge, lithium ions move from the negative electrode towards the positive electrode through the electrolyte, while electrons flow through the external circuit to supply electrical energy to the load.

During charging, the process is reversed.

The battery voltage, current, temperature, and state of charge are important parameters for evaluating battery performance.

## 5.3 Lithium-Ion Battery Equivalent Circuit Model

An equivalent circuit model represents the electrical behavior of a battery using electrical components such as voltage sources, resistors, and capacitors.

A first-order Thevenin equivalent circuit model can be considered for this project.

The model consists of:

- Open-circuit voltage source.
- Internal ohmic resistance.
- One parallel RC polarization branch.

The terminal voltage during discharge can be expressed as:

\[
V_t=V_{OC}-I_bR_0-V_1
\]

Where:

- \(V_t\) = Battery terminal voltage (V)
- \(V_{OC}\) = Open-circuit voltage (V)
- \(I_b\) = Battery discharge current (A)
- \(R_0\) = Internal ohmic resistance (Ohm)
- \(V_1\) = Polarization voltage (V)

The polarization voltage dynamics can be represented as:

\[
\frac{dV_1}{dt}=
-\frac{V_1}{R_1C_1}+\frac{I_b}{C_1}
\]

Where:

- \(R_1\) = Polarization resistance (Ohm)
- \(C_1\) = Polarization capacitance (F)

The battery parameters may vary with state of charge and temperature. Their variation will be considered according to the selected battery model and available data.

## 5.4 State of Charge (SOC)

State of Charge represents the remaining charge in a battery relative to its available capacity.

It is generally expressed as a percentage.

The SOC can be estimated using the Coulomb counting method:

\[
SOC(t)=SOC(0)-\frac{1}{3600Q_n}
\int_0^t I_b(\tau)d\tau
\]

Where:

- \(SOC(t)\) = Battery state of charge at time \(t\), expressed as a fraction.
- \(SOC(0)\) = Initial state of charge.
- \(Q_n\) = Nominal battery capacity in Ah.
- \(I_b\) = Battery discharge current in A.

For this equation, positive current represents battery discharge and negative current represents charging.

The SOC can also be expressed as a percentage by multiplying the fractional value by 100.

## 5.5 Battery Parameters

The following parameters are required for developing the battery simulation model.

| Parameter | Symbol | Unit |
|---|---|---|
| Nominal voltage | \(V_n\) | V |
| Nominal capacity | \(Q_n\) | Ah |
| Maximum voltage | \(V_{max}\) | V |
| Minimum voltage | \(V_{min}\) | V |
| Initial SOC | \(SOC_0\) | % |
| Internal resistance | \(R_0\) | Ohm |
| Polarization resistance | \(R_1\) | Ohm |
| Polarization capacitance | \(C_1\) | F |
| Battery temperature | \(T_b\) | °C |

The actual parameter values will be obtained from the selected battery datasheet or suitable experimental characterization.

## 5.6 Battery Power and Energy

Battery electrical power can be calculated using:

\[
P_b=V_tI_b
\]

Where:

- \(P_b\) = Battery terminal power (W)
- \(V_t\) = Battery terminal voltage (V)
- \(I_b\) = Battery current (A)

For the adopted current convention, positive power represents discharge and negative power represents charging.

The energy delivered during discharge can be calculated as:

\[
E_b=\frac{1}{3600}\int_0^t V_t(\tau)I_b(\tau)d\tau
\]

Where \(E_b\) is expressed in Wh.

## 5.7 Battery Simulation in MATLAB/Simulink

The Lithium-ion battery model will be implemented in MATLAB/Simulink.

The model will represent battery electrical behavior during vehicle operation.

The battery will supply electrical power to the PMSM motor drive system according to the simulated vehicle power demand.

The simulation will be used to investigate changes in battery voltage, current, SOC, and energy consumption during the localized driving cycle.

## 5.8 Battery Performance Evaluation Parameters

The following parameters will be considered:

### 5.8.1 Battery Voltage

Battery terminal voltage will be observed throughout the driving cycle to understand voltage variations under different load conditions.

### 5.8.2 Battery Current

Battery current will be analyzed to determine the electrical current required by the motor drive system.

### 5.8.3 State of Charge

SOC variation will be investigated to estimate battery charge depletion during vehicle operation.

### 5.8.4 Battery Power

Battery power will be calculated to understand the instantaneous electrical power demand.

### 5.8.5 Energy Consumption

Total energy consumption will be evaluated over the selected driving cycle.

Where appropriate, energy consumption may also be expressed in Wh/km.

## 5.9 Expected Simulation Outputs

The expected outputs include:

1. Battery voltage versus time.
2. Battery current versus time.
3. Battery SOC versus time.
4. Battery power versus time.
5. Battery energy consumption.
6. Battery operating behavior during the driving cycle.

## 5.10 Conclusion

The Lithium-ion battery model is an important part of the EV simulation system.

A suitable equivalent circuit model will be implemented in MATLAB/Simulink to evaluate battery behavior under the Kathmandu Valley localized driving cycle.

The simulation results will provide information about battery voltage, current, SOC, power, and energy consumption.
