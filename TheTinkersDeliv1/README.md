# ICS 4111: Embedded Systems & IoT — Semester Project Deliverable 1

**Group 4 — The Tinkers**

| No. | Student No. | Name                     |
| --- | ----------- | ------------------------ |
| 1   | 166263      | Waruhiu Jeremy Kang'ethe |
| 2   | 166390      | Muthii Eric Macharia     |
| 3   | 168656      | Deborah Rehana           |
| 4   | 166914      | Murega Kelvin Mutwiri    |
| 5   | 161492      | Sayialel Eric Lenina     |
| 6   | 167144      | Andrew Karanja Gathirwa  |

**Assigned Flower:** Carnations (_Dianthus caryophyllus_)

---

## 1. Environmental Requirements for Carnation Growth

Carnations are cool-season flowers that thrive under controlled greenhouse conditions. They require moderate temperatures, relatively low humidity, high light intensity, and well-drained soil. The table below summarises the optimal environmental parameters for successful carnation cultivation in a greenhouse setting.

| Parameter                         | Optimal Range / Recommendation                                                                                                                                                                                                                                                                                                                                       |
| --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Optimal Temperature Range**     | Day: 18–25 °C; Night: 10–15 °C. Temperatures consistently above 30 °C cause stress, thinner stems, and smaller blooms. Temperatures below 8–9 °C can halt flowering entirely.                                                                                                                                                                                        |
| **Optimal Relative Humidity**     | 50–65 % at the full-growth/flowering stage. During the initial establishment phase (first 3 weeks after planting), humidity can be maintained at 70–80 % to support root development. Prolonged high humidity encourages fungal diseases such as Botrytis and rust.                                                                                                  |
| **Recommended Soil Type**         | Well-drained sandy loam or loamy sand enriched with decomposed organic matter. Red loamy soils also perform well. Soils with excessive clay or silt should be amended with compost or coarse sand to improve aeration and drainage. Carnation roots penetrate 25–30 cm deep, so the soil should be worked to at least 40 cm.                                         |
| **Optimal Soil Moisture Content** | 50–70 % of field capacity. The soil should remain consistently moist but never waterlogged. Allow slight drying between irrigations to encourage deep root development. Drip/micro-irrigation delivering 5–6 L/m²/day is preferred; overhead watering should be avoided to keep foliage dry.                                                                         |
| **Optimal Soil pH Range**         | 5.5–6.5 (slightly acidic). Some sources extend this to 6.0–7.0 for certain cultivars. Excessively acidic soils reduce nutrient availability, while alkaline soils can cause micronutrient deficiencies.                                                                                                                                                              |
| **Sunlight Exposure**             | Minimum 6 hours of direct sunlight per day. Carnations are long-day plants requiring high light intensity — a minimum of 21,500 Lux for adequate photosynthesis, with the ability to handle up to 50,000 Lux. A critical photoperiod of approximately 13 hours supports optimal flowering. In extremely hot climates, partial afternoon shade can prevent scorching. |

### Additional Notes

- **LPG Heating Considerations:** Since Flora Farms greenhouses use LPG-based heating systems, monitoring for methane, butane, and propane gas leaks is essential for both plant health and human safety. Elevated concentrations of these gases can displace oxygen and harm both workers and plants.
- **Power Constraints:** All monitoring devices must operate within the power budget of the 200W solar panel and 12V 100Ah battery setup per greenhouse.
- **Irrigation:** The greenhouses are irrigated via a local river stream, and drip irrigation is the recommended delivery method for carnations to keep foliage dry and reduce disease risk.

---

## 2. Hardware Components List

The following table lists all hardware components required to build a Wi-Fi-enabled embedded monitoring device for the carnation greenhouse. The device will measure temperature, humidity, soil moisture, soil pH, light intensity, and LPG gas concentration.

### 2.1 Microcontroller and Communication

| Component                           | Quantity | Purpose                                                                                                                                                                  |
| ----------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| ESP32S DevKIT (30-Pin, Wi-Fi + BLE) | 2        | Main microcontroller for sensor data acquisition, processing, and Wi-Fi communication to the cloud platform. Two units are needed for the multi-ESP32 schematic designs. |

### 2.2 Sensors

| Component                                      | Quantity | Purpose                                                                                                                                                      |
| ---------------------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| DHT22 (AM2302) Temperature & Humidity Sensor   | 1        | Measures ambient air temperature (−40 to 80 °C, ±0.5 °C accuracy) and relative humidity (0–100 %, ±2–5 % accuracy).                                          |
| MQ-5 LPG/Natural Gas/Coal Gas Sensor           | 1        | Detects methane, butane, and propane concentrations from the LPG heating system. High sensitivity to combustible gases.                                      |
| Capacitive Soil Moisture Sensor (v1.2 or v2.0) | 1        | Measures volumetric soil moisture content via capacitive sensing. Corrosion-resistant compared to resistive alternatives.                                    |
| Analog Soil pH Sensor Module (with BNC probe)  | 1        | Measures soil pH in the 0–14 range to ensure the growing medium stays within 5.5–6.5.                                                                        |
| BH1750 Digital Light Intensity Sensor (I2C)    | 1        | Measures ambient light intensity in Lux (1–65,535 Lux range) to verify the greenhouse meets the minimum 21,500 Lux requirement for carnation photosynthesis. |

### 2.3 Display

| Component                                   | Quantity | Purpose                                                                             |
| ------------------------------------------- | -------- | ----------------------------------------------------------------------------------- |
| 1.3" White IIC I2C 128×64 OLED LCD (SH1106) | 1        | Displays real-time sensor readings locally at the greenhouse for on-site personnel. |

### 2.4 Actuator / Control

| Component                                   | Quantity | Purpose                                                                                                                                                                                                             |
| ------------------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 5V 1-Channel Low Level Trigger Relay Module | 1        | Enables the ESP32 to switch higher-voltage loads (e.g., triggering alerts, controlling ventilation fans, or activating irrigation solenoid valves). Required for the relay-interfaced schematic design (Design 4c). |

### 2.5 Power Supply Components

| Component                                              | Quantity | Purpose                                                                                                                                                           |
| ------------------------------------------------------ | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| LM7805 5V Voltage Regulator (or buck converter module) | 1        | Steps down the 12V battery supply to a stable 5V rail for the ESP32 and relay module.                                                                             |
| AMS1117 3.3V Voltage Regulator                         | 1        | Provides a regulated 3.3V supply for sensors that require it (e.g., capacitive soil moisture sensor). May be omitted if using the ESP32's onboard 3.3V regulator. |
| 100µF Electrolytic Capacitor (16V or higher)           | 2        | Smooths input/output voltage at the voltage regulators.                                                                                                           |
| 100nF (0.1µF) Ceramic Capacitor                        | 4        | Decoupling capacitors placed near sensor VCC pins and the ESP32 power pins to filter high-frequency noise.                                                        |

### 2.6 Passive Components

| Component                      | Quantity | Purpose                                                                                            |
| ------------------------------ | -------- | -------------------------------------------------------------------------------------------------- |
| 10kΩ Resistor (1/4W)           | 3        | Pull-up resistor for DHT22 data line; voltage divider for MQ-5 analog output; general-purpose use. |
| 4.7kΩ Resistor (1/4W)          | 2        | Alternative pull-up value for I2C SDA/SCL lines (OLED, BH1750).                                    |
| 1kΩ Resistor (1/4W)            | 2        | Current-limiting resistors for indicator LEDs.                                                     |
| 220Ω Resistor (1/4W)           | 2        | Current-limiting resistors for status LEDs.                                                        |
| LEDs (Red, Green — 3mm or 5mm) | 2        | Visual indicators for power status and alarm/alert conditions.                                     |

### 2.7 Prototyping Tools and Accessories

| Component                             | Quantity | Purpose                                                                                |
| ------------------------------------- | -------- | -------------------------------------------------------------------------------------- |
| Full-size Breadboard (830 tie-points) | 2        | Primary prototyping platform for assembling and testing the circuit without soldering. |
| Male-to-Male Jumper Wires             | 30       | Connections on the breadboard.                                                         |
| Male-to-Female Jumper Wires           | 20       | Connections between breadboard and sensor/module header pins.                          |
| Female-to-Female Jumper Wires         | 10       | Direct module-to-module connections where needed.                                      |
| Micro-USB Cable                       | 2        | Programming and powering the ESP32 boards during development.                          |
| Multimeter                            | 1        | Measuring voltage, current, and resistance during prototyping and debugging.           |

---

## 3. Component Datasheets

The table below provides links to datasheets or product documentation for each of the five components specified in the project instructions.

| Component                                        | Datasheet / Product Page Link                                                                                                                                                                                                                                              |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1.3" White IIC 128×64 OLED LCD (SH1106)**      | [SH1106 Driver IC Datasheet (Sino Wealth)](https://www.velleman.eu/downloads/29/infosheets/sh1106_datasheet.pdf) \| [Product Page (Smart Prototyping)](https://www.smart-prototyping.com/1_3-inch-OLED-Display-SH1106-SPI-I2C-128-64)                                      |
| **ESP32S DevKIT Wi-Fi + BLE Module (30-Pin)**    | [ESP32 Series Datasheet (Espressif)](https://www.espressif.com/sites/default/files/documentation/esp32_datasheet_en.pdf) \| [ESP32-DevKitC Getting Started Guide](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/hw-reference/esp32/get-started-devkitc.html) |
| **DHT22 (AM2302) Temperature & Humidity Sensor** | [AM2302/DHT22 Datasheet (Aosong via Adafruit)](https://cdn-shop.adafruit.com/datasheets/Digital+humidity+and+temperature+sensor+AM2302.pdf) \| [SparkFun DHT22 Datasheet](https://cdn.sparkfun.com/assets/f/7/d/9/c/DHT22.pdf)                                             |
| **MQ-5 LPG, Natural Gas, Coal Gas Sensor**       | [MQ-5 Datasheet (Winsen)](https://www.winsen-sensor.com/d/files/MQ-5.pdf) \| [MQ-5 Datasheet (Seeed Studio Wiki)](https://files.seeedstudio.com/wiki/Grove-Gas_Sensor-MQ5/res/MQ-5.pdf)                                                                                    |
| **5V 1-Channel Low Level Trigger Relay Module**  | [1-Channel Relay Module User Guide (HandsOnTec)](https://handsontec.com/dataspecs/relay/1Ch-relay.pdf) \| [Product Page (ThinkRobotics)](https://thinkrobotics.com/products/1-channel-relay-module-shield-5v)                                                              |

---

## 4. Schematic Diagrams

> **Note:** This section will be completed by a team member and added to this document. The three required designs are:
>
> **Design (a):** 1 ESP32S connected to 1 MQ-5, 1 DHT22, and 1 OLED LCD.

![Design A Schematic](images/schematic-a.jpg)

> **Design (b):** 1 ESP32S connected to 1 MQ-5, interfaced directly with another ESP32S connected to 1 DHT22.
>
> ![Design B Schematic](images/schematic-b.jpg)

> **Design (c):** 1 ESP32S connected to 1 DHT22 connected to 1 Relay, which is connected to another ESP32S connected to 1 MQ-5.
>
> Each schematic will include appropriate passive components (resistors, capacitors, voltage dividers) at a level of detail comparable to the reference research paper provided in the project brief.

---

## 5. Evidence of Groupwork

## ![Group Photo](images/groupphoto.jpg)

_Submitted by Group 4 — The Tinkers | ICS 4111: Embedded Systems & IoT | April–July 2026_
