# FreeRTOS Multisensor Room Monitoring System

A small ESP32 room monitor that reads temperature, humidity, light, and motion, displays them on an OLED, and sounds a temperature warning. Built with native ESP-IDF and FreeRTOS, with a circuit configured for Wokwi.

## Project Overview

A room can be warm, dim, or empty, and one sensor cannot tell the whole story. This project brings several readings together on a simple screen. Turn the rotary encoder to choose a page, change the simulated room conditions, and see how the monitor responds. A buzzer signals temperatures at or beyond the configured limits, while motion determines whether the display stays active.

Developed for BCA152 Laboratory Activity 1, this project is also an exercise in giving several embedded tasks different responsibilities without making them fight over shared resources. This README includes the project story and technical documentation requested for the Hackster.io showcase.

**Current evidence:** the repository contains the application source and Wokwi configuration. Unit-test implementations, recorded functional results, static-analysis findings, circuit screenshots, and a demonstration recording are not included yet. The descriptions below follow the source code; they do not establish that every scenario has passed testing.

## Motivation

The idea is to make room conditions easy to check through a local interface. The OLED keeps readings visible, the encoder makes navigation straightforward, and the buzzer gives an audible temperature warning.

It also makes FreeRTOS easier to understand through a practical example. Reading a sensor every two seconds should not determine how often the system responds to motion or an encoder turn. Separate tasks let each job follow its own timing, while queues and event bits keep the tasks connected.

## Features

- Temperature and relative humidity from a DHT22.
- Relative light level from an LDR, mapped to 0–100%.
- Four OLED pages: temperature, humidity, light, and motion.
- Clockwise and counterclockwise page navigation with wraparound.
- A 1 kHz buzzer alarm at temperatures **at or below 18 °C** or **at or above 30 °C**.
- ACTIVE and INACTIVE states, with display blanking after more than 15 seconds without motion.
- Six FreeRTOS tasks, three queues, a queue set, an event group, and a logging mutex.

## Learning Objectives

This project puts the following ideas into practice:

- Building an ESP32 application with native ESP-IDF through PlatformIO.
- Connecting a simulated circuit to firmware in Wokwi.
- Assigning priorities based on response time and acceptable delays.
- Using periodic delays and blocking waits to share CPU time.
- Passing sensor snapshots through queues and representing state with event bits.
- Protecting shared diagnostic output with a mutex.
- Separating decision logic from hardware control for testing.
- Supporting public technical claims with recorded verification evidence.

## System Architecture

The ESP32 collects the environmental readings and motion state, then updates the display and temperature alarm. Encoder navigation runs independently of sensor sampling.

```mermaid
flowchart LR
    DHT["DHT22: temperature and humidity"] --> ESP["ESP32 / ESP-IDF / FreeRTOS"]
    LDR["LDR: relative light"] --> ESP
    PIR["PIR: motion"] --> ESP
    ENC["Rotary encoder: page selection"] --> ESP
    ESP --> OLED["SSD1306 OLED"]
    ESP --> BUZZER["Temperature alarm buzzer"]
```

*Figure 1. Hardware overview: four input devices feed the ESP32, which drives the OLED and buzzer.*

## FreeRTOS Architecture

Each task has one main job. Sensor readings are copied into separate queues so the display and alarm each receive their own copy. A single queue with two consumers would distribute messages between them rather than deliver every reading to both.

```mermaid
flowchart TD
    ST["SensorTask"] --> SQ["sensorQueue"]
    ST --> AQ["alarmQueue"]
    IT["InputTask"] --> IQ["inputQueue"]
    SQ --> QS["displayQueue: queue set"]
    IQ --> QS
    QS --> DT["DisplayTask"]
    AQ --> AT["AlarmTask"]
    DT --> OLED["OLED"]
    AT --> BZ["Buzzer"]
    MT["MotionTask"] -->|"updates EVENT_MOTION"| EG["stateEventGroup"]
    EG -->|"motion and active bits"| SST["StateTask"]
    SST -->|"updates EVENT_ACTIVE"| EG
    EG -.->|"active state"| DT
    EG -.->|"motion snapshot"| ST
```

*Figure 2. Task communication: the queue set wakes the display for readings or navigation; event bits carry motion and activity state.*

## Hardware / Simulated Components

| Component | Quantity | Role |
| --- | ---: | --- |
| ESP32 DevKit | 1 | Runs ESP-IDF and FreeRTOS |
| DHT22 | 1 | Temperature and humidity input |
| Photoresistor sensor module | 1 | Analog light input |
| PIR motion sensor | 1 | Motion input |
| KY-040 rotary encoder | 1 | Page selection; push button is unused |
| SSD1306 I2C OLED, 128 × 64 | 1 | Local readout at address `0x3C` |
| Buzzer | 1 | Audible temperature warning |
| 10 kΩ resistor | 1 | DHT22 data pull-up in the simulation |
| 220 Ω resistor | 1 | Series resistor in the simulated buzzer connection |

### Circuit

The complete simulated wiring is stored in [diagram.json](diagram.json). The devices share ground and use the ESP32's 3.3 V rail in that circuit.

**Circuit screenshot pending:** add a Wokwi capture with readable component labels and connections. Suggested caption: “Wokwi circuit showing the ESP32, environmental sensors, rotary encoder, OLED, and buzzer.” No circuit screenshot is currently included.

## Pin Configuration

| Device signal | ESP32 GPIO / interface |
| --- | --- |
| DHT22 data | GPIO 18 |
| LDR analog output | GPIO 25, ADC2 channel 8 |
| PIR output | GPIO 19 |
| Encoder CLK | GPIO 32 |
| Encoder DT | GPIO 33 |
| OLED SDA | GPIO 21 |
| OLED SCL | GPIO 22 |
| Buzzer drive | GPIO 27, LEDC channel 0 |

The LDR connection in `diagram.json` is **GPIO 25**, matching the ADC2/channel-8 selection in `src/sensors.cpp`. GPIO 34 is not used for the LDR in this version.

## Task Design

Task creation is defined in [src/rtos_objects.cpp](src/rtos_objects.cpp). Stack sizes below are the byte counts passed to ESP-IDF's `xTaskCreate()`.

| Task | Priority | Stack bytes | Trigger / typical blocked condition | Responsibility |
| --- | ---: | ---: | --- | --- |
| `SensorTask` | 2 | 4096 | 2-second schedule with `vTaskDelayUntil()`; queue sends can also block | Read DHT22 and LDR, capture motion, send snapshots |
| `DisplayTask` | 1 | 4096 | Wait on queue set with `portMAX_DELAY` | Own OLED access and render the selected page |
| `InputTask` | 3 | 2048 | 10 ms schedule with `vTaskDelayUntil()` | Process encoder direction and queue page changes |
| `AlarmTask` | 2 | 2048 | Wait on `alarmQueue` with `portMAX_DELAY` | Evaluate temperature and control the buzzer |
| `MotionTask` | 3 | 2048 | `vTaskDelay()` for 100 ms | Read PIR and update its event bit |
| `StateTask` | 3 | 2048 | `vTaskDelay()` for 100 ms | Track inactivity and update the active state |

Input, motion, and state checks use priority 3 because delayed responses would make navigation and wake-up feel sluggish. Sensor and alarm tasks use priority 2 because temperature decisions follow the slower sensor updates. Display work uses priority 1 because it can tolerate some delay. These priorities describe scheduling urgency, not measured response-time guarantees.

`vTaskDelayUntil()` schedules against a previous wake time, so normal execution time does not get added to every sampling interval. `vTaskDelay()` waits relative to where it is called, allowing execution time to accumulate as drift. Slow sensor operations or full queues can still cause a missed sampling deadline.

A task is **Running** while executing, **Ready** when it can run but is waiting for CPU time, and **Blocked** while waiting for a delay or queue event. A high-priority task does not run while blocked.

## Inter-Task Communication

The sensor payload is defined in [include/sensors.h](include/sensors.h):

```cpp
typedef struct {
    float temperature;
    float humidity;
    int lightLevel;
    bool motionDetected;
} SensorData;
```

| Object | Producer / consumer | Purpose |
| --- | --- | --- |
| `sensorQueue` | Sensor → Display | Five `SensorData` entries for the OLED |
| `alarmQueue` | Sensor → Alarm | Five independent `SensorData` entries for alarm decisions |
| `inputQueue` | Input → Display | Five `uint8_t` page selections |
| `displayQueue` | Sensor/input queues → Display | Queue set with capacity for ten member-queue entries |
| `stateEventGroup` | Motion and State; read by State, Sensor, and Display | Motion and activity flags |
| `stateSemaphore` | Sensor, Input, Motion, and State | Mutex around application diagnostic logging |

Despite its name, `stateSemaphore` is created with `xSemaphoreCreateMutex()`. Its shared resource is the serial diagnostic output. Sensor readings, encoder messages, motion messages, and state changes come from competing tasks. Taking the same mutex prevents their protected log operations from overlapping and helps keep output readable. State flags themselves are accessed through the event-group API.

| Event bit | Producer | Consumers | Set / clear behavior |
| --- | --- | --- | --- |
| `EVENT_ACTIVE` (`BIT0`) | Initialization and StateTask | StateTask, DisplayTask | Set at startup and wake-up; cleared after inactivity |
| `EVENT_MOTION` (`BIT1`) | MotionTask | StateTask, SensorTask | Set while PIR is high; cleared while PIR is low |
| `EVENT_ALARM` (`BIT2`) | None | None | Defined but unused; alarm control uses its queue |

## State Machine

The monitor starts ACTIVE. PIR activity refreshes the last-motion time. After more than 15,000 ms without motion, StateTask clears `EVENT_ACTIVE`. New motion restores it.

```mermaid
stateDiagram-v2
    [*] --> ACTIVE: Startup
    ACTIVE --> ACTIVE: Motion refreshes timer
    ACTIVE --> INACTIVE: No motion for more than 15 seconds
    INACTIVE --> INACTIVE: No motion
    INACTIVE --> ACTIVE: Motion detected
```

*Figure 3. Activity state machine: inactivity blanks the display, and motion restores the active state.*

INACTIVE currently changes display content only. Sampling, encoder processing, motion detection, and alarms continue. The OLED is cleared or redrawn when DisplayTask next receives a queue event; state changes do not directly wake it. Blanking or restoring the screen may therefore wait until the next sensor update or encoder event. The ESP32 does not enter a low-power sleep mode.

## How It Works

1. `app_main()` creates the event group, queues, mutex, and six tasks.
2. SensorTask reads the DHT22 and LDR on a nominal two-second schedule. The custom DHT22 driver uses timed GPIO reads and a critical section during its 40-bit data transfer.
3. The LDR raw reading is clamped between `Bright = 32` and `Dark = 4063`, then converted using `lightPercent = (4063 - raw) * 100 / (4063 - 32)`. The queued value is an integer percentage, not calibrated lux.
4. Each snapshot goes separately to the display and alarm queues.
5. The encoder interrupt records direction, and InputTask processes it. Clockwise navigation follows Temperature → Humidity → Light → Motion → Temperature; counterclockwise navigation reverses the order.
6. AlarmTask calls `evaluateTemperature()` and passes the result to `Buzzer_State()`. Temperatures strictly between 18 °C and 30 °C are NORMAL; both boundary values activate the alarm.
7. MotionTask and StateTask maintain event flags. DisplayTask checks the active flag whenever it handles a queue event, then draws the selected page or blanks the screen.

## Repository Structure

```text
FreeRTOS_Multisensor_Room_Monitoring_System/
|-- include/              # Module interfaces and shared declarations
|   `-- OLED/             # SSD1306 public interface
|-- src/
|   |-- main.cpp          # Task bodies and application entry point
|   |-- rtos_objects.cpp  # RTOS object and task creation
|   |-- sensors.cpp       # DHT22 and LDR acquisition
|   |-- display.cpp       # OLED initialization and rendering
|   |-- input.cpp         # Encoder handling and navigation
|   |-- alarm.cpp         # Temperature decisions and buzzer control
|   |-- motion.cpp        # PIR sampling
|   |-- system_state.cpp  # Inactivity and state decisions
|   `-- OLED/             # SSD1306 driver implementation
|-- test/                 # Currently contains the test README only
|-- lib/                  # PlatformIO library directory
|-- CMakeLists.txt
|-- platformio.ini
|-- sdkconfig.esp32dev
|-- diagram.json
|-- wokwi.toml
`-- README.md
```

## Getting Started

Use Visual Studio Code with PlatformIO IDE and the Wokwi extension. Physical hardware is not needed for this simulation workflow. Configure Wokwi access for your installed extension.

```bash
git clone https://github.com/REGINE-BERMUDO/FreeRTOS_Multisensor_Room_Monitoring_System.git
cd FreeRTOS_Multisensor_Room_Monitoring_System
```

Open the folder containing `platformio.ini` in VS Code and allow PlatformIO to install the ESP32 tools. Run the following commands from a PlatformIO terminal.

## Building the Project

```bash
pio run -e esp32dev
```

The environment uses `espressif32`, board `esp32dev`, and framework `espidf`. A successful build produces `.pio/build/esp32dev/firmware.bin` and `firmware.elf`, referenced by `wokwi.toml`. Serial output is configured for 115200 baud.

## Running the Wokwi Simulation

1. Build the firmware.
2. Open the VS Code Command Palette and run **Wokwi: Start Simulator**.
3. Check serial output for the room monitor startup message.
4. Adjust the DHT22 and photoresistor controls, turn the encoder, and trigger the PIR.
5. Compare the OLED, buzzer, and serial output with the verification cases below.

Rebuild after source changes so the simulator uses the updated firmware.

## Unit Testing

The lab requires at least **13 meaningful unit tests**. They are not implemented in this checkout; `test/` contains only its introductory README.

| Logic | Minimum cases | Required coverage |
| --- | ---: | --- |
| Temperature alarm | 5 | Below 18 °C, exactly 18 °C, normal value, exactly 30 °C, above 30 °C |
| Display navigation | 4 | Forward/reverse transitions and both wraparound directions |
| System state | 4 | ACTIVE before timeout, ACTIVE after timeout, INACTIVE without motion, INACTIVE with motion |

`evaluateTemperature()` and `evaluate_State()` separate decisions from hardware actions, but their files still include ESP-IDF dependencies. Host-based tests need those decisions isolated or suitable test support. Navigation helpers are private to `input.cpp` and need a testable interface. Also test exactly 15,000 ms: the current timeout comparison is strictly greater than that value.

After implementing and configuring the tests, run:

```bash
pio test
```

No passing test count is claimed here.

## Static Code Analysis

```bash
pio check
```

No analysis report is committed, and `platformio.ini` does not explicitly select a check tool. Configure the intended analyzer as needed, inspect its output, and record meaningful findings with their cause and resolution. Output alone does not explain whether a finding affects behavior.

| Finding | File / line | Cause | Resolution / status |
| --- | --- | --- | --- |
| Results not yet recorded | — | No committed findings report | Run analysis and replace this row with actual findings |

## Functional Verification

This is a verification plan, not a completed test record. Record actual behavior before marking any case PASS or FAIL.

| ID | Input / stimulus | Expected result | Actual observation | Status |
| --- | --- | --- | --- | --- |
| FT-01 | Set 28 °C; select temperature page | OLED updates to about 28.0 C | Not recorded | Pending |
| FT-02 | Set 65% humidity; select humidity page | OLED updates to about 65.0 RH | Not recorded | Pending |
| FT-03 | Change light input; select light page | Relative light percentage changes | Not recorded | Pending |
| FT-04 | Turn encoder clockwise through all pages | Next page, including Motion → Temperature | Not recorded | Pending |
| FT-05 | Turn encoder counterclockwise through all pages | Previous page, including Temperature → Motion | Not recorded | Pending |
| FT-06 | Set temperature to 31 °C | Buzzer activates after a sensor update | Not recorded | Pending |
| FT-07 | Return temperature to 25 °C | Buzzer stops after a sensor update | Not recorded | Pending |
| FT-08 | Trigger PIR while ACTIVE | Motion is logged; system remains ACTIVE | Not recorded | Pending |
| FT-09 | Leave PIR low for more than 15 seconds | INACTIVE logged; OLED blanks on a later display event | Not recorded | Pending |
| FT-10 | Trigger PIR while INACTIVE | ACTIVE logged; OLED returns on a later display event | Not recorded | Pending |

Also check 17 °C and the exact 18 °C and 30 °C boundaries. All three should activate the buzzer in the current implementation.

### Deliberate FreeRTOS Fault Experiments

The lab asks for three temporary experiments: remove a task's blocking delay, give a frequently executing task an unnecessarily high priority, and remove the logging mutex. Record actual effects on responsiveness and output, then restore the intended implementation. Results are not recorded yet. Task starvation and interleaved logs are possible effects to investigate, not established observations.

## Demonstration

A useful demonstration should show the monitor as someone would use it: browse all four pages, change sensor values, trigger an alarm, return to normal, wait for inactivity, and use motion to wake the display.

**Finished-system screenshot pending:** add a running Wokwi capture with a readable OLED page. Suggested caption: “Room monitor displaying a live temperature reading while ACTIVE.”

**Video pending:** add the demonstration link after recording. Neither screenshot nor video evidence is currently committed.

## Engineering Decisions

- **Separate tasks for different timing needs.** The two-second sensor cycle does not determine how often input or motion is checked.
- **Queues for readings.** Consumers receive copied snapshots rather than reading a structure while another task changes it.
- **One OLED owner.** Keeping drawing inside DisplayTask avoids competing application tasks changing the screen.
- **A queue set for display events.** The display waits for either readings or navigation without continuously polling both queues.
- **Event bits for shared state.** Several tasks can inspect motion and activity without needing a new message for every read.
- **Separate decisions and hardware actions.** Temperature boundaries are easier to test when comparisons are separate from PWM calls.

## Challenges Encountered

The implementation highlights a few design challenges. The DHT22 needs microsecond timing, so its driver uses short polling loops and protects the data-read section. That trades some scheduling flexibility for timing control during the transfer.

The display receives both sensor snapshots and navigation messages. The queue set brings both into one task, but the display still needs valid sensor data before rendering a page. Keeping state changes and screen updates in step is another challenge: changing an event bit alone does not wake a task waiting on a queue set.

These challenges are visible in the code. A debugging history and measured effects have not been recorded; expand this section with actual observations after verification.

## Lessons Learned

The design illustrates why waiting is part of good task design. A blocked task leaves CPU time for other work, while repeated polling without blocking can interfere with the rest of the application.

It also shows that queues, mutexes, and event groups solve different problems. Queues move readings, the mutex protects shared output operations, and event bits describe state. Giving each object a clear purpose makes the application easier to explain and debug.

Documentation needs the same care as code. A relative percentage should not be presented as measured lux, and a planned test should not be reported as a passing result. Repeatable tests and recorded observations are the next step in supporting the design.

## Limitations

- The circuit targets Wokwi; physical-hardware behavior has not been established in this repository.
- Light values use fixed raw endpoints and represent relative brightness, not calibrated lux.
- INACTIVE blanks the OLED but does not suspend sampling, disable encoder processing, or put the ESP32 to sleep.
- Screen blanking and restoration depend on a later queue event, so they are not immediate state-transition actions.
- Failed DHT22 reads are queued as 0 °C and 0% humidity. That temperature can trigger a low alarm without distinguishing a sensor error from a real reading.
- The LDR function returns success even if the ADC read fails, so an error can appear as zero light.
- The display's local sensor snapshot is not initialized before its first sensor message. An earlier input event can cause invalid readings to be rendered.
- Encoder direction uses a single pending flag/value; rapid turns can overwrite unprocessed movement. Physical switch bounce needs validation.
- The buzzer starts with nonzero PWM duty and may sound before the first temperature decision.
- Unit tests, analysis findings, functional results, fault-experiment records, and required screenshots remain to be added. The ESP32 platform version is not pinned for reproducible toolchain setup.

## Future Improvements

- Initialize display data and show a waiting message until a valid reading arrives.
- Include sensor-validity flags and distinguish sensor faults from environmental alarms.
- Notify the display directly when activity changes.
- Extract pure alarm, navigation, and state decisions for automated tests.
- Check hardware and FreeRTOS initialization results and handle failures.
- Improve encoder buffering and debounce behavior for physical hardware.
- Validate light scaling on hardware and investigate actual power-saving modes.
- Record verification results, screenshots, and a demonstration before publication.

## GitHub Repository

Source and simulation configuration: [REGINE-BERMUDO / FreeRTOS_Multisensor_Room_Monitoring_System](https://github.com/REGINE-BERMUDO/FreeRTOS_Multisensor_Room_Monitoring_System).

This README contains the Hackster-style project documentation. A published Hackster.io article URL has not yet been recorded. Before publication, complete the lab's build, testing, analysis, and functional-verification steps, then push the verified source. The handout also requests adding Paul Rodolf P. Castor as a Hackster.io collaborator for accreditation; that account action is separate from this README update.

## References and Acknowledgments

- **BCA152 Laboratory Activity 1**, supplied handout: project requirements, verification cases, and portfolio documentation guidance.
- [Espressif ESP-IDF documentation](https://docs.espressif.com/projects/esp-idf/en/stable/esp32/): ESP32 drivers and FreeRTOS integration.
- [FreeRTOS documentation](https://www.freertos.org/Documentation/00-Overview): scheduling, queues, event groups, and mutexes.
- [PlatformIO documentation](https://docs.platformio.org/): configuration, builds, testing, and static analysis.
- [Wokwi documentation](https://docs.wokwi.com/): simulated components and VS Code simulation.
- The bundled SSD1306 driver credits **Jonathan Wåhrenberg**, copyright 2025, under the MIT SPDX identifier in its source headers. Retain those notices when reusing the driver.
