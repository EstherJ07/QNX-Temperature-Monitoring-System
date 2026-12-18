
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


## QNX Architecture and Communication Flow

```mermaid
flowchart TD
    A([Start]) --> B[QNX Neutrino RTOS]
    B --> C[Execute Embedded C Application]
    C --> D[Open GPIO Resource Manager]
    D --> E["open(/dev/gpio/msg)"]
    E --> F[Configure GPIO Pins]

    F --> G[Prepare GPIO Message]
    G --> H["Set _io_msg Header"]
    H --> I[Set GPIO Manager ID]
    I --> J[Set Command Subtype]

    J --> K["MsgSend() - QNX IPC"]
    K --> L[GPIO Resource Manager]
    L --> M[Perform GPIO Read / Write]
    M --> N[Send Response]

    N --> O[DHT11 Sensor Data Processing]
    O --> P["CLOCK_MONOTONIC - Pulse Timing"]
    P --> Q[Temperature Decision]

    Q --> R{Temperature Range}
    R -->|Below 30°C| S[Green LED]
    R -->|30°C to below 40°C| T[Yellow LED]
    R -->|40°C and above| U[Red LED]

    S --> V[Wait 2 Seconds]
    T --> V
    U --> V
    V --> G
```

## QNX Concepts and Implementation

The main focus of this project is the implementation of QNX Neutrino RTOS concepts for hardware communication and GPIO control.

### 1. QNX Neutrino RTOS
The application is developed using Embedded C and runs in the QNX Neutrino RTOS environment.

### 2. Inter-Process Communication (IPC)
QNX message passing is used to communicate with the GPIO resource manager. The `MsgSend()` function sends GPIO commands and waits for a response.

### 3. Resource Manager
The application accesses the GPIO resource manager through the device path `/dev/gpio/msg`, using the `open()` system call.

### 4. Message Structure
A custom message structure containing the GPIO pin number and its value is used to communicate GPIO operations.

### 5. GPIO Message Operations

Three command subtypes are defined:

- `GPIO_SET_MODE` – Configures GPIO pin direction.
- `GPIO_WRITE` – Controls LED output.
- `GPIO_READ` – Reads the DHT11 data pin.

### 6. Timing Services
The `clock_gettime()` function with `CLOCK_MONOTONIC` is used to measure signal pulse durations while receiving DHT11 sensor data.

### 7. Microkernel Architecture
QNX Neutrino follows a microkernel architecture. The application uses QNX system services and message-passing mechanisms to access hardware resources.

### Key QNX Implementation

| QNX Concept | Function / Implementation |
|---|---|
| IPC | `MsgSend()` |
| Resource Manager Access | `open("/dev/gpio/msg", O_RDWR)` |
| Message Structure | `gpio_message_t` |
| GPIO Configuration | `GPIO_SET_MODE` |
| GPIO Output | `GPIO_WRITE` |
| GPIO Input | `GPIO_READ` |
| Timing Service | `clock_gettime(CLOCK_MONOTONIC, ...)` |

**Key Highlight:** This project demonstrates QNX message-based communication between an Embedded C application and a GPIO resource manager for sensor interfacing and hardware control.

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


## 13. Source Code

The following Embedded C program implements temperature and humidity monitoring using the DHT11 sensor and controls three LEDs based on predefined temperature thresholds. QNX message passing is used for GPIO communication.

### Program

```c
#include <stdio.h>
#include <stdlib.h>
#include <stdint.h>
#include <unistd.h>
#include <fcntl.h>
#include <time.h>
#include <sys/neutrino.h>
#include <sys/iomsg.h>
#include <sys/iomgr.h>

/* GPIO pins */
#define DHT11_PIN   4
#define GREEN_LED   17
#define YELLOW_LED  27
#define RED_LED     22

/* Temperature thresholds */
#define NORMAL_TEMP 30.0f
#define HIGH_TEMP   40.0f

#define INPUT       0
#define OUTPUT      1
#define LOW         0
#define HIGH        1

/* QNX GPIO commands */
#define GPIO_MANAGER (_IOMGR_PRIVATE_BASE + 35)

#define GPIO_SET_MODE 0
#define GPIO_WRITE    2
#define GPIO_READ     3

static int gpio_fd = -1;

typedef struct
{
    struct _io_msg hdr;
    unsigned gpio;
    unsigned value;
} gpio_message_t;


/* Configure GPIO direction */
int gpio_mode(unsigned pin, unsigned mode)
{
    gpio_message_t msg = {0};

    msg.hdr.type = _IO_MSG;
    msg.hdr.mgrid = GPIO_MANAGER;
    msg.hdr.subtype = GPIO_SET_MODE;

    msg.gpio = pin;
    msg.value = mode;

    return MsgSend(gpio_fd, &msg,
                   sizeof(msg), NULL, 0);
}


/* Write GPIO output */
int gpio_write(unsigned pin, unsigned value)
{
    gpio_message_t msg = {0};

    msg.hdr.type = _IO_MSG;
    msg.hdr.mgrid = GPIO_MANAGER;
    msg.hdr.subtype = GPIO_WRITE;

    msg.gpio = pin;
    msg.value = value;

    return MsgSend(gpio_fd, &msg,
                   sizeof(msg), NULL, 0);
}


/* Read GPIO input */
int gpio_read(unsigned pin)
{
    gpio_message_t msg = {0};

    msg.hdr.type = _IO_MSG;
    msg.hdr.mgrid = GPIO_MANAGER;
    msg.hdr.subtype = GPIO_READ;

    msg.gpio = pin;
    msg.value = 1;

    if (MsgSend(gpio_fd, &msg, sizeof(msg),
                &msg, sizeof(msg)) != 0)
    {
        return -1;
    }

    return (int)msg.value;
}


/* Time in microseconds */
uint64_t micros(void)
{
    struct timespec ts;

    clock_gettime(CLOCK_MONOTONIC, &ts);

    return (uint64_t)ts.tv_sec * 1000000ULL
           + ts.tv_nsec / 1000ULL;
}


/* Wait for GPIO signal */
int wait_level(int level, unsigned timeout_us)
{
    uint64_t start = micros();

    while (1)
    {
        int state = gpio_read(DHT11_PIN);

        if (state < 0)
            return -1;

        if (state == level)
            return 0;

        if (micros() - start >= timeout_us)
            return -1;
    }
}


/* Read DHT11 temperature and humidity */
int dht11_read(float *temperature,
               float *humidity)
{
    uint8_t data[5] = {0};
    uint64_t start;
    uint64_t duration;

    /* Send start signal */
    if (gpio_mode(DHT11_PIN, OUTPUT) != 0)
        return -1;

    if (gpio_write(DHT11_PIN, LOW) != 0)
        return -1;

    usleep(20000);

    /* Release DATA pin */
    if (gpio_mode(DHT11_PIN, INPUT) != 0)
        return -1;

    /* Wait for DHT11 response */
    if (wait_level(LOW, 200) != 0)
        return -1;

    if (wait_level(HIGH, 200) != 0)
        return -1;

    if (wait_level(LOW, 200) != 0)
        return -1;

    /* Receive 40 bits */
    for (int i = 0; i < 40; i++)
    {
        if (wait_level(HIGH, 150) != 0)
            return -1;

        start = micros();

        if (wait_level(LOW, 150) != 0)
            return -1;

        duration = micros() - start;

        data[i / 8] <<= 1;

        if (duration > 45)
        {
            data[i / 8] |= 1;
        }
    }

    /* Check sensor data */
    uint8_t checksum =
        (uint8_t)(data[0] + data[1] +
                  data[2] + data[3]);

    if (checksum != data[4])
        return -2;

    *humidity = data[0] + data[1] / 10.0f;

    *temperature =
        (data[2] & 0x7F) + data[3] / 10.0f;

    if (data[2] & 0x80)
        *temperature = -*temperature;

    return 0;
}


/* Control the three LEDs */
int set_leds(int green, int yellow, int red)
{
    int error = 0;

    error |= gpio_write(GREEN_LED, green);
    error |= gpio_write(YELLOW_LED, yellow);
    error |= gpio_write(RED_LED, red);

    return error;
}


/* Main program */
int main(void)
{
    float temperature = 0.0f;
    float humidity = 0.0f;
    int status;

    setvbuf(stdout, NULL, _IONBF, 0);

    printf("================================\n");
    printf(" TEMPERATURE MONITORING SYSTEM\n");
    printf(" Raspberry Pi - QNX RTOS\n");
    printf("================================\n");

    /* Open GPIO resource manager */
    gpio_fd = open("/dev/gpio/msg", O_RDWR);

    if (gpio_fd < 0)
    {
        perror("GPIO open failed");
        return EXIT_FAILURE;
    }

    /* Initialize GPIO pins */
    if (gpio_mode(GREEN_LED, OUTPUT) != 0 ||
        gpio_mode(YELLOW_LED, OUTPUT) != 0 ||
        gpio_mode(RED_LED, OUTPUT) != 0 ||
        gpio_mode(DHT11_PIN, INPUT) != 0)
    {
        printf("GPIO initialization failed\n");

        close(gpio_fd);
        return EXIT_FAILURE;
    }

    /* Initially all LEDs OFF */
    if (set_leds(LOW, LOW, LOW) != 0)
    {
        printf("GPIO output failed\n");
        close(gpio_fd);
        return EXIT_FAILURE;
    }

    sleep(2);

    while (1)
    {
        status = dht11_read(&temperature,
                            &humidity);

        if (status != 0)
        {
            printf("DHT11 reading failed: %d\n",
                   status);

            /* Switch off LEDs on sensor failure */
            if (set_leds(LOW, LOW, LOW) != 0)
                break;

            sleep(2);
            continue;
        }

        printf("\nTemperature : %.1f C\n",
               temperature);

        printf("Humidity    : %.1f %%\n",
               humidity);

        if (temperature < NORMAL_TEMP)
        {
            status = set_leds(HIGH, LOW, LOW);

            printf("Status: NORMAL\n");
            printf("GREEN LED ON\n");
        }
        else if (temperature < HIGH_TEMP)
        {
            status = set_leds(LOW, HIGH, LOW);

            printf("Status: MODERATE\n");
            printf("YELLOW LED ON\n");
        }
        else
        {
            status = set_leds(LOW, LOW, HIGH);

            printf("Status: EXTREME HEAT\n");
            printf("RED LED ON\n");
        }

        if (status != 0)
        {
            printf("GPIO output failed\n");
            break;
        }

        sleep(2);
    }

    /* Turn OFF all LEDs before exit */
    set_leds(LOW, LOW, LOW);

    close(gpio_fd);

    return EXIT_SUCCESS;
}
```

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
