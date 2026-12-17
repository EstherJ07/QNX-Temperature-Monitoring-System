
# Temperature Monitoring and Multi-Level Alert System Using QNX

## Project Overview

The **Temperature Monitoring and Multi-Level Alert System Using QNX** is an embedded systems project developed using Raspberry Pi 4 and QNX Neutrino Real-Time Operating System.

The system uses a DHT11 sensor to periodically monitor temperature and humidity. Based on the measured temperature, it activates one of three LEDs to indicate the environmental condition.

## Objectives

- Monitor temperature and humidity using the DHT11 sensor.
- Process sensor readings using Embedded C.
- Implement GPIO communication in the QNX environment.
- Provide three levels of temperature indication.
- Use QNX message passing for communication with the GPIO resource manager.

## Hardware Requirements

| Component | Purpose |
|---|---|
| Raspberry Pi 4 | Main processing unit |
| DHT11 Sensor | Temperature and humidity measurement |
| Green LED | Normal temperature indication |
| Yellow LED | Moderate temperature indication |
| Red LED | Extreme temperature indication |
| Resistors | LED current limiting |
| Breadboard and Jumper Wires | Circuit connections |

## Software Requirements

- QNX Neutrino RTOS
- QNX Momentics IDE
- Embedded C
- GPIO Resource Manager
- QNX Message Passing API

## GPIO Pin Configuration

| Component | Raspberry Pi GPIO (BCM) |
|---|---|
| DHT11 Data | GPIO 4 |
| Green LED | GPIO 17 |
| Yellow LED | GPIO 27 |
| Red LED | GPIO 22 |

## System Architecture

The DHT11 sensor collects environmental data and sends it to the Raspberry Pi. The QNX application processes the readings and communicates with the GPIO resource manager using message passing. The appropriate LED is activated according to the temperature range.

### Architecture Diagram

```text
        +----------------------+
        |     DHT11 Sensor     |
        | Temperature &        |
        | Humidity Measurement |
        +----------+-----------+
                   |
                   v
        +----------------------+
        |     Raspberry Pi 4   |
        |   Hardware Platform  |
        +----------+-----------+
                   |
                   v
        +----------------------+
        |    QNX Neutrino RTOS |
        |                      |
        |  Temperature Monitor |
        |      Embedded C      |
        +----------+-----------+
                   |
                   v
        +----------------------+
        |   GPIO Resource      |
        |      Manager         |
        |   /dev/gpio/msg      |
        +----------+-----------+
                   |
             MsgSend() IPC
                   |
                   v
        +----------------------+
        | Temperature Decision |
        |       Making         |
        +----------+-----------+
                   |
          +--------+--------+
          |        |        |
          v        v        v
        GREEN    YELLOW     RED
         LED       LED      LED
       NORMAL   MODERATE  EXTREME
```

## Block Diagram

```text
+-------------+
| DHT11 Sensor|
+------+------+
       |
       v
+-------------------+
| Raspberry Pi 4    |
+---------+---------+
          |
          v
+-------------------+
| QNX Application   |
| Temperature Read  |
| and Processing    |
+---------+---------+
          |
          v
+-------------------+
| Temperature       |
| Comparison        |
+---------+---------+
          |
    +-----+------+
    |     |      |
    v     v      v
  <30°C  30-40°C >=40°C
    |     |      |
    v     v      v
  GREEN YELLOW  RED
   LED    LED    LED
```

## Working Principle

1. The application starts and opens the GPIO resource manager.
2. The GPIO pins are configured as input or output.
3. The DHT11 sensor is initialized to begin data transmission.
4. The application reads 40 bits of sensor data.
5. A checksum is performed to verify the received data.
6. Temperature and humidity values are extracted.
7. The temperature is compared with predefined thresholds.
8. The corresponding LED is activated.
9. The process repeats at regular two-second intervals.

## Temperature Thresholds

| Temperature Range | Condition | LED Status |
|---|---|---|
| Below 30°C | Normal | Green ON |
| 30°C to below 40°C | Moderate | Yellow ON |
| 40°C and above | Extreme Heat | Red ON |

Only one LED is activated at a time.

## Algorithm

```text
       START
          |
          v
 Open GPIO Resource Manager
          |
          v
 Configure GPIO Pins
          |
          v
 Initialize DHT11 Sensor
          |
          v
 Read Sensor Data
          |
          v
 Check Data Checksum
          |
     +----+----+
     |         |
   Invalid   Valid
     |         |
     v         v
 Turn OFF   Extract
 All LEDs   Temperature
     |         |
     |         v
     |    Compare Temperature
     |         |
     |    +----+-----+
     |    |    |     |
     |   <30  <40   >=40
     |    |    |     |
     |    v    v     v
     |  GREEN YELLOW RED
     |    ON   ON    ON
     |    |    |     |
     +----+----+-----+
               |
               v
          Wait 2 Seconds
               |
               v
          Repeat Process
```

## QNX Concepts Used

### QNX Neutrino RTOS
Provides the operating system environment for executing the temperature monitoring application.

### Microkernel Architecture
QNX follows a microkernel architecture, where services such as device management and resource management operate outside the kernel.

### Inter-Process Communication (IPC)
The `MsgSend()` function is used to send GPIO commands to the resource manager and wait for a reply.

### Resource Manager
The application opens the GPIO resource manager through `/dev/gpio/msg` to access GPIO operations.

### GPIO Operations
GPIO pins are configured as input for sensor reading and output for controlling LEDs.

### CLOCK_MONOTONIC
Used to measure elapsed time while reading the DHT11 sensor's data pulses.

## Error Handling

- Sensor readings are checked using a checksum.
- If the sensor reading fails, all LEDs are switched OFF.
- The application waits for two seconds before attempting another reading.
- GPIO communication errors are checked during operation.

## Output
### Hardware Demonstration

<img width="900" height="1600" alt="image" src="https://github.com/user-attachments/assets/8fa588a2-5069-442c-b17b-7560483b5c63" />

## Expected Test Cases

| Test Case | Temperature | Expected LED |
|---|---|---|
| Normal Condition | 25°C | Green |
| Moderate Condition | 35°C | Yellow |
| Extreme Condition | 42°C | Red |
| Invalid Sensor Reading | No valid reading | All LEDs OFF |

## Future Enhancements

- Add an LCD or OLED display to show temperature and humidity.
- Integrate a buzzer for audible alerts.
- Add Wi-Fi connectivity for remote monitoring.
- Store temperature readings for data analysis.
- Integrate an automatic cooling fan for temperature control.

## Applications

- Industrial temperature monitoring
- Server room monitoring
- Laboratory environmental monitoring
- Embedded safety systems
- Smart monitoring applications

## Conclusion

The project demonstrates temperature monitoring and multi-level alert indication using Raspberry Pi 4 and QNX Neutrino RTOS. It combines sensor interfacing, GPIO control, Embedded C programming, and QNX message-passing concepts to provide a simple temperature-based alert system.

---

**Technologies:** C | QNX Neutrino RTOS | Raspberry Pi 4 | DHT11 | GPIO | IPC
