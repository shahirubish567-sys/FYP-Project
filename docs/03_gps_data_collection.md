# 3. GPS-Based Driving Data Collection

## 3.1 Introduction

Real-world driving data is an important requirement for developing a localized driving cycle.

In this project, GPS data collected from an actual vehicle will be used to investigate driving characteristics within Kathmandu Valley.

The collected data will provide information about vehicle movement over time and will serve as the basis for developing a localized speed-time driving cycle.

## 3.2 Data Collection Method

The driving data will be collected using a GPS-enabled device installed or carried in an actual vehicle during driving.

The vehicle will be operated on selected routes within Kathmandu Valley to capture real-world driving conditions.

GPS measurements will be recorded during the driving process and stored for subsequent processing and analysis.

The following information will be recorded where available:

| Parameter | Description |
|---|---|
| Timestamp | Date and time of each GPS measurement |
| Latitude | Geographic latitude of the vehicle |
| Longitude | Geographic longitude of the vehicle |
| Vehicle speed | Speed recorded by the GPS device |
| Altitude | Elevation information, if available |
| Route information | Selected driving route |

## 3.3 Study Area and Route Selection

The study area for data collection is Kathmandu Valley, Nepal.

Selected routes will be used to capture representative driving conditions.

Route selection will consider relevant characteristics such as:

- Urban road conditions.
- Traffic congestion.
- Stop-and-go driving.
- Road sections with varying speed conditions.
- Road gradients, where relevant data is available.

The exact routes and their characteristics will be documented after the data collection process.

## 3.4 GPS Data Acquisition Procedure

The general data collection procedure will consist of the following steps:

1. Select the driving routes within Kathmandu Valley.
2. Prepare and configure the GPS-enabled device.
3. Record the GPS data during actual vehicle operation.
4. Store the recorded data in a suitable digital format.
5. Organize the collected data according to timestamps and driving routes.
6. Check the recorded data for missing, invalid, or inconsistent values.
7. Prepare the data for further processing.

## 3.5 Data Preprocessing

The raw GPS data may contain missing records, measurement errors, irregular sampling intervals, or inaccurate speed readings.

Therefore, preprocessing will be performed before developing the driving cycle.

The preprocessing stages may include:

### 3.5.1 Data Cleaning

Identify and handle:

- Missing timestamps.
- Invalid geographic coordinates.
- Duplicate records.
- Missing or invalid speed values.
- Abnormal GPS measurements.

### 3.5.2 Time Synchronization

Organize the collected measurements according to their timestamps.

If the GPS sampling interval is irregular, the data may require resampling or interpolation to obtain a consistent time series.

The selected sampling interval and processing method will be documented.

### 3.5.3 Speed Data Processing

Vehicle speed will be extracted from the GPS records where available.

If speed must be calculated from consecutive GPS coordinates, the distance travelled between consecutive positions and the corresponding time difference will be used.

The processed speed data will be checked for unrealistic fluctuations and measurement errors.

### 3.5.4 Data Segmentation

The collected driving data may be divided into individual trips or route sections.

This will help in analyzing different driving conditions and preparing the final localized driving cycle.

## 3.6 Driving Cycle Development

After preprocessing, the speed-time data will be used to develop the Kathmandu Valley localized driving cycle.

The driving cycle will represent vehicle speed variation over time.

The resulting speed-time profile will be prepared in a suitable format for the EV simulation model.

The final driving cycle development procedure will be documented according to the actual data processing and cycle construction method.

## 3.7 Application in EV Performance Evaluation

The developed driving cycle will be used as the reference speed input for the electric vehicle simulation.

The simulation will investigate the operating requirements of the PMSM motor and Lithium-ion battery under the selected driving conditions.

The evaluated parameters may include:

- Motor speed.
- Motor torque.
- Motor power.
- Motor efficiency, if supported by the model.
- Battery voltage.
- Battery current.
- Battery state of charge (SOC).
- Battery energy consumption.

## 3.8 Data Storage and Documentation

The collected GPS data will be stored in a structured digital format for further analysis.

The data files will be organized according to the selected routes and collection sessions.

Relevant information about the GPS device, sampling interval, collection date, route, and preprocessing procedure will be maintained as part of the project documentation.

## 3.9 Conclusion

GPS-based real-world data collection provides the foundation for developing a localized driving cycle for Kathmandu Valley.

The collected and processed speed-time data will be used as an input for simulation-based evaluation of the PMSM motor and Lithium-ion battery.

This approach will help investigate EV performance under the selected real-world driving conditions.
