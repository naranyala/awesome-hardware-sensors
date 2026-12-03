# Awesome Hardware Sensors

> A curated list of hardware sensor resources: tools, utilities, libraries, frameworks, reference data, and development platforms.

> Resources are organized by function. Entries include objective specifications (interface, accuracy, range, protocol) where available. Open-source projects indicate license type.

## Contents

- [Hardware Monitoring](#hardware-monitoring)
  - [Linux](#linux)
  - [Windows](#windows)
  - [Cross-Platform](#cross-platform)
- [Sensor Libraries & Drivers](#sensor-libraries--drivers)
  - [C / C++ (Manufacturer Official)](#c--c-manufacturer-official)
  - [Arduino](#arduino)
  - [ESP-IDF (ESP32)](#esp-idf-esp32)
  - [Raspberry Pi / Linux SBC](#raspberry-pi--linux-sbc)
  - [Python](#python)
  - [ROS / Robotics](#ros--robotics)
- [Communication Protocols](#communication-protocols)
  - [Protocol Specifications](#protocol-specifications)
  - [Bus Tools & Utilities](#bus-tools--utilities)
  - [Protocol Analyzers](#protocol-analyzers)
- [Sensor Types](#sensor-types)
  - [Temperature & Humidity](#temperature--humidity)
  - [Pressure & Barometric](#pressure--barometric)
  - [Gas & Air Quality](#gas--air-quality)
  - [Motion & Orientation (IMU)](#motion--orientation-imu)
  - [Light & Optical](#light--optical)
  - [Distance & Proximity](#distance--proximity)
  - [Current, Voltage & Power](#current-voltage--power)
  - [Magnetic & Compass](#magnetic--compass)
  - [GPS & GNSS](#gps--gnss)
  - [Biometric & Physiological](#biometric--physiological)
  - [Soil & Water Moisture](#soil--water-moisture)
  - [Sound & Acoustic](#sound--acoustic)
  - [Force, Weight & Torque](#force-weight--torque)
  - [Radiation & UV](#radiation--uv)
  - [pH, Conductivity & Water Quality](#ph-conductivity--water-quality)
  - [Encoder & Position](#encoder--position)
  - [Vibration & Acceleration](#vibration--acceleration)
- [Sensor Fusion & Filtering](#sensor-fusion--filtering)
- [Signal Conditioning & ADC](#signal-conditioning--adc)
- [Data Logging & Sensor Data Collection](#data-logging--sensor-data-collection)
- [Industrial & Automotive Sensors](#industrial--automotive-sensors)
- [Sensor Firmware & Embedded Platforms](#sensor-firmware--embedded-platforms)
- [Simulation & Virtual Hardware](#simulation--virtual-hardware)
- [Sensor Hardware Platforms & Breakout Boards](#sensor-hardware-platforms--breakout-boards)
- [Sensor-Specific Tools](#sensor-specific-tools)
- [Calibration](#calibration)
- [Standards & Specifications](#standards--specifications)
- [Reference Material](#reference-material)
  - [Datasheets & Component Search](#datasheets--component-search)
  - [Kernel & Driver Documentation](#kernel--driver-documentation)
  - [Technical Tutorials](#technical-tutorials)

---

## Hardware Monitoring

### Linux

| Tool | Metrics | Interface | Notes |
|------|---------|-----------|-------|
| [lm-sensors](https://github.com/lm-sensors/lm-sensors) | Temperature, voltage, fan speed | `hwmon` sysfs, I²C | Uses kernel `hwmon` subsystem |
| [s-tui](https://github.com/amanusk/s-tui) | CPU temperature, frequency, power, utilization | Terminal (ncurses), `cpuidle`, `rapl` | Stress testing with real-time graphs |
| [Psensor](https://wpitchoune.net/psensor/) | Temperature, fan speed | lm-sensors, XNVCtrl, NVML | GTK-based graphical frontend for lm-sensors |
| [ipmitool](https://github.com/ipmitool/ipmitool) | BMC/IPMI sensor data | IPMI over LAN/USB | Server management; reads SDR repository |
| [nvme-cli](https://github.com/linux-nvme/nvme-cli) | NVMe temperature, health, SMART | NVMe IOCTL | Provides `nvme smart-log` for drive sensors |
| [smartmontools](https://www.smartmontools.org/) | Drive SMART attributes | ATA/NVMe ioctl | `smartctl` for HDD/SSD health monitoring |
| [PowerTOP](https://github.com/fenrus75/powertop) | Power consumption per device | sysfs, tracepoints | Intel-developed; diagnoses power issues |
| [turbostat](https://www.kernel.org/doc/html/latest/admin-guide/pm/turbostat.html) | CPU frequency, C-states, power, temperature | MSR, cpuid | Part of `linux-tools`; reads MSRs directly |
| [thermald](https://github.com/intel/thermal_daemon) | Thermal zones, cooling devices | sysfs `thermal/` | Intel thermal management daemon; prevents throttling |
| [radeontop](https://github.com/clbr/radeontop) | GPU utilization, VRAM, bus | `/sys/class/drm/` | AMD GPU monitoring |
| [intel_gpu_top](https://gitlab.freedesktop.org/drm/igt-gpu-tools) | Intel GPU engines, frequency, power | perf, sysfs | Part of `igt-gpu-tools` |
| [nvidia-smi](https://developer.nvidia.com/nvidia-system-management-interface) | GPU temp, utilization, memory, power | NVML | NVIDIA proprietary; part of driver package |
| [Glances](https://github.com/nicolargo/glances) | System-wide sensors | psutil, lm-sensors, IPMI | Extensible via plugins; REST API available |
| [Netdata](https://github.com/netdata/netdata) | System metrics, sensors, applications | `/proc`, `/sys`, plugins | Real-time web dashboard; 1-second granularity |
| [hardinfo](https://github.com/lpereira/hardinfo) | Hardware inventory | `/proc`, DMI, sysfs | System profiler with sensor section |
| [i7z](https://github.com/ajaiantilal/i7z) | CPU frequency, C-states, temperature | MSR, cpuid | Intel Core i3/i5/i7/i9 specific |
| [zenmonitor](https://github.com/ocerman/zenmonitor) | AMD CPU voltage, frequency, power | `k10temp`, `zenpower` | AMD Ryzen specific |
| [zenpower](https://github.com/ocerman/zenpower) | AMD CPU temperature, power, SVI2 | MSR | Kernel module for Ryzen SVI2 power data |
| [jetson_stats](https://github.com/rbonghi/jetson_stats) | Jetson CPU/GPU temp, clock, power | sysfs, I²C | NVIDIA Jetson platform monitoring |
| [raspi-config / vcgencmd](https://www.raspberrypi.com/documentation/computers/os.html#vcgencmd) | SoC temperature, voltage, clock | Broadcom mailbox | Raspberry Pi firmware interface |

### Windows

| Tool | Metrics | Architecture | Notes |
|------|---------|-------------|-------|
| [HWiNFO](https://www.hwinfo.com/) | Comprehensive: temp, voltage, power, current, clock | Ring0 kernel driver | Reads from SMBus, EC, MSR, ACPI; supports 300+ motherboards |
| [Libre Hardware Monitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) | Temp, voltage, fan, load, clock | WinRing0, Ring0 | Open-source fork of Open Hardware Monitor; C# |
| [Open Hardware Monitor](https://openhardwaremonitor.org/) | Temp, voltage, fan, load, clock | WinRing0 | Original open-source project; less actively maintained |
| [HWMonitor](https://www.cpuid.com/softwares/hwmonitor.html) | Temp, voltage, fan, clock | CPUID driver | Proprietary; from CPUID (makers of CPU-Z) |
| [Core Temp](https://www.alcpu.com/CoreTemp/) | CPU core temperature, load, power | MSR, driver | Per-core digital thermal sensor readings |
| [RealTemp](http://www.techpowerup.com/realtemp/) | CPU temperature (Intel) | MSR | Reads Intel DTS/TjMax; last updated 2014 |
| [GPU-Z](https://www.techpowerup.com/gpuz/) | GPU temp, clock, memory, power, fan | vendor SDKs, NVML | BIOS info, sensor logging to file |
| [MSI Afterburner](https://www.msi.com/Landing/afterburner) | GPU/CPU temp, utilization, FPS, clock | RTSS overlay | Includes RivaTuner Statistics Server for OSD |
| [SpeedFan](http://www.almico.com/speedfan.php) | Temp, voltage, fan, S.M.A.R.T. | Custom driver | Can control fan speeds via PWM; last updated 2017 |
| [Argus Monitor](https://www.argus-monitor.com/en/) | Temp, fan, S.M.A.R.T. | Driver | Fan control with temperature-based curves; proprietary |
| [AIDA64](https://www.aida64.com/) | Full system sensors | Driver | Commercial; includes stability test |
| [Speccy](https://www.ccleaner.com/speccy) | Hardware inventory, temperatures | WMI, driver | From Piriform; read-only reporting |
| [OpenHardwareMonitorLib](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor#api) | Sensor data via .NET API | Library | Can be embedded in other applications |

### Cross-Platform

| Tool | Platforms | Language | Notes |
|------|-----------|----------|-------|
| [btop](https://github.com/aristocratos/btop) | Linux, macOS, Windows | C++ | Terminal UI; uses `/sys`, `NtQuerySystemInformation`, or `/proc` |
| [bottom](https://github.com/ClementTsang/bottom) | Linux, macOS, Windows | Rust | Terminal UI; sensor support via `sysinfo` crate |
| [rvictl / PowerMetrics](https://eclecticlight.co/2022/06/13/how-macs-manage-temperature-and-fans/) | macOS | Apple | `sudo powermetrics` reads SMC sensor data |
| [HardwareMonitoring](https://github.com/MarkhamLee/HardwareMonitoring) | Linux (x86/ARM64), Windows | Python | Uses Libre Hardware Monitor, psutil, gputil, NVIDIA SMI |
| [prometheus-node-exporter](https://github.com/prometheus/node_exporter) | Linux, macOS, Windows | Go | `hwmon` collector, IPMI, thermal zones; exports to Prometheus |

---

## Sensor Libraries & Drivers

### C / C++ (Manufacturer Official)

| Library | Sensor(s) | Interface | Repository |
|---------|-----------|-----------|------------|
| Bosch Sensortec BME280 | Temperature, humidity, pressure | I²C, SPI | [github.com/boschsensortec/BME280_SensorAPI](https://github.com/boschsensortec/BME280_SensorAPI) |
| Bosch Sensortec BME680 | Temperature, humidity, pressure, gas resistance | I²C, SPI | [github.com/boschsensortec/BME680_SensorAPI](https://github.com/boschsensortec/BME680_SensorAPI) |
| Bosch Sensortec BMP388 | Barometric pressure | I²C, SPI | [github.com/boschsensortec/BMP3-SensorAPI](https://github.com/boschsensortec/BMP3-SensorAPI) |
| Bosch Sensortec BNO055 | 9-DoF absolute orientation (sensor fusion on-chip) | I²C, UART | [github.com/boschsensortec/BNO055_SensorAPI](https://github.com/boschsensortec/BNO055_SensorAPI) |
| Bosch Sensortec BMI323 | 6-DoF IMU (accelerometer + gyroscope) | I²C, SPI | [github.com/boschsensortec/BMI323_SensorAPI](https://github.com/boschsensortec/BMI323_SensorAPI) |
| Sensirion SCD4x | CO₂, temperature, humidity (NDIR) | I²C | [github.com/Sensirion/arduino-i2c-scd4x](https://github.com/Sensirion/arduino-i2c-scd4x) |
| Sensirion SPS30 | Particulate matter PM1.0/2.5/4/10 | UART, I²C | [github.com/Sensirion/embedded-sps](https://github.com/Sensirion/embedded-sps) |
| Sensirion SHT4x | Temperature, humidity | I²C | [github.com/Sensirion/i2c-sht4x-arduino](https://github.com/Sensirion/i2c-sht4x-arduino) |
| STMicroelectronics LPS22HB | Barometric pressure (260–1260 hPa) | I²C, SPI | [github.com/STMicroelectronics/lps22hb-pid](https://github.com/STMicroelectronics/lps22hb-pid) |
| STMicroelectronics LIS2DH | 3-axis accelerometer | I²C, SPI | [github.com/STMicroelectronics/lis2dh-pid](https://github.com/STMicroelectronics/lis2dh-pid) |
| STMicroelectronics VL53L1X | Time-of-Flight ranging (up to 4m) | I²C | [github.com/stm32duino/VL53L1X](https://github.com/stm32duino/VL53L1X) |
| TE Connectivity MS5837 | Pressure (for water depth) | I²C | [github.com/bluerobotics/BlueRobotics_MS5837_Library](https://github.com/bluerobotics/BlueRobotics_MS5837_Library) |
| ScioSense ENS160 | TVOC, eCO₂ | I²C | [github.com/sciosense/ENS160_driver](https://github.com/sciosense/ENS160_driver) |
| ams OSRAM AS7341 | 11-channel visible light spectrum | I²C | [github.com/ams-osram/AS7341](https://github.com/ams-osram) |
| Melexis MLX90640 | 32×24 IR thermal array | I²C | [github.com/melexis/mlx90640-library](https://github.com/melexis/mlx90640-library) |

### Arduino

| Library | Sensor(s) | Interface | Repository |
|---------|-----------|-----------|------------|
| [Adafruit Unified Sensor](https://github.com/adafruit/Adafruit_Sensor) | Base class for all Adafruit sensors | — | [github.com/adafruit/Adafruit_Sensor](https://github.com/adafruit/Adafruit_Sensor) |
| [DHT sensor library](https://github.com/adafruit/DHT-sensor-library) | DHT11, DHT22, AM2302 | Single-wire | [github.com/adafruit/DHT-sensor-library](https://github.com/adafruit/DHT-sensor-library) |
| [OneWire](https://github.com/PaulStoffregen/OneWire) | DS18B20, DS18S20, DS2438 | OneWire | [github.com/PaulStoffregen/OneWire](https://github.com/PaulStoffregen/OneWire) |
| [DallasTemperature](https://github.com/milesburton/Arduino-Temperature-Control-Library) | DS18B20, DS18S20 (via OneWire) | OneWire | [github.com/milesburton/Arduino-Temperature-Control-Library](https://github.com/milesburton/Arduino-Temperature-Control-Library) |
| [Adafruit BME280](https://github.com/adafruit/Adafruit_BME280_Library) | BME280 | I²C, SPI | [github.com/adafruit/Adafruit_BME280_Library](https://github.com/adafruit/Adafruit_BME280_Library) |
| [Adafruit BMP280](https://github.com/adafruit/Adafruit_BMP280_Library) | BMP280, BMP180 | I²C, SPI | [github.com/adafruit/Adafruit_BMP280_Library](https://github.com/adafruit/Adafruit_BMP280_Library) |
| [Adafruit BNO055](https://github.com/adafruit/Adafruit_BNO055) | BNO055 | I²C, UART | [github.com/adafruit/Adafruit_BNO055](https://github.com/adafruit/Adafruit_BNO055) |
| [Adafruit MPU6050](https://github.com/adafruit/Adafruit_MPU6050) | MPU6050 | I²C | [github.com/adafruit/Adafruit_MPU6050](https://github.com/adafruit/Adafruit_MPU6050) |
| [MPU6050 (jrowberg)](https://github.com/jrowberg/i2cdevlib) | MPU6050, MPU9150 | I²C | [github.com/jrowberg/i2cdevlib](https://github.com/jrowberg/i2cdevlib) |
| [RTClib](https://github.com/adafruit/RTClib) | DS1307, DS3231, PCF8523, PCF8563 | I²C | [github.com/adafruit/RTClib](https://github.com/adafruit/RTClib) |
| [TinyGPS++](https://github.com/mikalhart/TinyGPSPlus) | NMEA GPS modules | UART | [github.com/mikalhart/TinyGPSPlus](https://github.com/mikalhart/TinyGPSPlus) |
| [Adafruit SSD1306](https://github.com/adafruit/Adafruit_SSD1306) | OLED displays (for sensor readout) | I²C, SPI | [github.com/adafruit/Adafruit_SSD1306](https://github.com/adafruit/Adafruit_SSD1306) |
| [BH1750](https://github.com/claws/BH1750) | BH1750 ambient light | I²C | [github.com/claws/BH1750](https://github.com/claws/BH1750) |
| [HX711 Arduino](https://github.com/bogde/HX711) | HX711 load cell ADC | Digital (clock+data) | [github.com/bogde/HX711](https://github.com/bogde/HX711) |
| [Ultrasonic](https://github.com/JRodrigoTech/Ultrasonic-HC-SR04) | HC-SR04, HC-SR05 | Digital trigger/echo | [github.com/JRodrigoTech/Ultrasonic-HC-SR04](https://github.com/JRodrigoTech/Ultrasonic-HC-SR04) |
| [LiquidCrystal_I2C](https://github.com/johnrickman/LiquidCrystal_I2C) | LCD via I²C backpack | I²C | [github.com/johnrickman/LiquidCrystal_I2C](https://github.com/johnrickman/LiquidCrystal_I2C) |
| [SensorManager](https://github.com/SensorManager/sensor-manager) | Multi-sensor scheduling | — | [github.com/SensorManager/sensor-manager](https://github.com/SensorManager/sensor-manager) |
| [RunningAverage](https://github.com/RobTillaart/RunningAverage) | Running average for smoothing | — | [github.com/RobTillaart/RunningAverage](https://github.com/RobTillaart/RunningAverage) |
| [ClosedCube SHT30](https://github.com/closedcube/ClosedCube_SHT30_Arduino) | SHT30 sensor library | I²C | [github.com/closedcube/ClosedCube_SHT30_Arduino](https://github.com/closedcube/ClosedCube_SHT30_Arduino) |
| [ClosedCube HDC1000](https://github.com/closedcube/ClosedCube_HDC1000_Arduino) | HDC1000 temperature/humidity | I²C | [github.com/closedcube/ClosedCube_HDC1000_Arduino](https://github.com/closedcube/ClosedCube_HDC1000_Arduino) |
| [ClosedCube TMP112](https://github.com/closedcube/ClosedCube_TMP112_Arduino) | TMP112 temperature sensor | I²C | [github.com/closedcube/ClosedCube_TMP112_Arduino](https://github.com/closedcube/ClosedCube_TMP112_Arduino) |
| [ClosedCube TSYS01](https://github.com/closedcube/ClosedCube_TSYS01_Arduino) | TSYS01 temperature sensor | I²C | [github.com/closedcube/ClosedCube_TSYS01_Arduino](https://github.com/closedcube/ClosedCube_TSYS01_Arduino) |
| [ClosedCube OPT3001](https://github.com/closedcube/ClosedCube_OPT3001_Arduino) | OPT3001 ambient light sensor | I²C | [github.com/closedcube/ClosedCube_OPT3001_Arduino](https://github.com/closedcube/ClosedCube_OPT3001_Arduino) |
| [SparkFun Qwiic Scale (NAU7802)](https://github.com/sparkfun/SparkFun_Qwiic_Scale_Library_NAU7802) | NAU7802 24-bit load cell ADC | I²C | [github.com/sparkfun/SparkFun_Qwiic_Scale_Library_NAU7802](https://github.com/sparkfun/SparkFun_Qwiic_Scale_Library_NAU7802) |
| [SparkFun LSM6DSO](https://github.com/sparkfun/SparkFun_LSM6DSO_Arduino_Library) | LSM6DSO IMU | I²C, SPI | [github.com/sparkfun/SparkFun_LSM6DSO_Arduino_Library](https://github.com/sparkfun/SparkFun_LSM6DSO_Arduino_Library) |
| [SparkFun SGP40](https://github.com/sparkfun/SparkFun_SGP40_Arduino_Library) | SGP40 VOC index gas sensor | I²C | [github.com/sparkfun/SparkFun_SGP40_Arduino_Library](https://github.com/sparkfun/SparkFun_SGP40_Arduino_Library) |
| [SparkFun AS7341](https://github.com/sparkfun/SparkFun_AS7341_Arduino_Library) | AS7341 11-channel spectral sensor | I²C | [github.com/sparkfun/SparkFun_AS7341_Arduino_Library](https://github.com/sparkfun/SparkFun_AS7341_Arduino_Library) |
| [Seeed SHT35](https://github.com/Seeed-Studio/Grove_Temperature_And_Humidity_Sensor) | SHT35 high-precision humidity | I²C | [github.com/Seeed-Studio/Grove_Temperature_And_Humidity_Sensor](https://github.com/Seeed-Studio/Grove_Temperature_And_Humidity_Sensor) |
| [Seeed SGP30](https://github.com/Seeed-Studio/Grove_SGP30_Air_Quality_Sensor) | SGP30 gas sensor | I²C | [github.com/Seeed-Studio/Grove_SGP30_Air_Quality_Sensor](https://github.com/Seeed-Studio/Grove_SGP30_Air_Quality_Sensor) |
| [Seeed PMSA003I](https://github.com/Seeed-Studio/Seeed_Arduino_PM2_5) | PMSA003I PM2.5 sensor | I²C, UART | [github.com/Seeed-Studio/Seeed_Arduino_PM2_5](https://github.com/Seeed-Studio/Seeed_Arduino_PM2_5) |
| [DFRobot SEN0193 Capacitive Soil Moisture](https://github.com/DFRobot/DFRobot_CAP_MOISTURE) | Capacitive soil moisture | Analog | [github.com/DFRobot/DFRobot_CAP_MOISTURE](https://github.com/DFRobot/DFRobot_CAP_MOISTURE) |
| [Bosch BSEC2 Library](https://github.com/boschsensortec/Bosch-BSEC2-Library) | BME680/BME688 IAQ processing | I²C, SPI | [github.com/boschsensortec/Bosch-BSEC2-Library](https://github.com/boschsensortec/Bosch-BSEC2-Library) |
| [AirGradient Air Quality](https://github.com/airgradienthq/arduino) | PMS5003, SCD40, SGP30, BME680 | I²C, UART | [github.com/airgradienthq/arduino](https://github.com/airgradienthq/arduino) |
| [EnviroDIY ModularSensors](https://github.com/EnviroDIY/ModularSensors) | Environmental sensor interface | Various | [github.com/EnviroDIY/ModularSensors](https://github.com/EnviroDIY/ModularSensors) |
| [SensorHub](https://github.com/styropyr0/SensorHub) | I²C sensor communication hub | I²C | [github.com/styropyr0/SensorHub](https://github.com/styropyr0/SensorHub) |

### ESP-IDF (ESP32)

| Library | Description | Repository |
|---------|-------------|------------|
| [esp-idf-lib](https://github.com/UncleRus/esp-idf-lib) | 100+ sensor and peripheral drivers for ESP-IDF and ESP8266 RTOS SDK | Supports BME280, BMP280, DHT, DS18B20, MPU6050, HMC5883L, and more |
| [esp32-camera](https://github.com/espressif/esp32-camera) | ESP32 camera driver (OV2640, OV3660, OV5640, OV7670, OV7725) | DVP interface; JPEG hardware encoder support |
| [ESP-IDF BME680](https://github.com/UncleRus/esp-idf-lib/tree/master/components/bme680) | BME680 driver for ESP-IDF | I²C, SPI |
| [ESP-IDF SHT3x](https://github.com/UncleRus/esp-idf-lib/tree/master/components/sht3x) | SHT30/SHT31/SHT35 driver for ESP-IDF | I²C |
| [ESP-IDF VL53L0X](https://github.com/UncleRus/esp-idf-lib/tree/master/components/vl53l0x) | VL53L0X ToF driver for ESP-IDF | I²C |
| [ESP-IDF ADC](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/peripherals/adc.html) | Built-in ADC1/ADC2 with calibration | 12-bit SAR ADC |
| [ESP-IDF TWAI](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/api-reference/peripherals/twai.html) | Two-Wire Automotive Interface (CAN bus) | ESP-IDF CAN driver |

### Raspberry Pi / Linux SBC

| Library | Language | Description | Repository |
|---------|----------|-------------|------------|
| [gpiozero](https://gpiozero.readthedocs.io/) | Python | High-level GPIO interface; built-in classes for DHT22, MCP3008, motion sensor, distance sensor | [github.com/gpiozero/gpiozero](https://github.com/gpiozero/gpiozero) |
| [pigpio](https://abyz.me.uk/rpi/pigpio/) | C, Python | GPIO library with hardware PWM, waveforms, I²C, SPI, serial | Daemon-based; supports multiple clients |
| [wiringPi](https://github.com/WiringPi/WiringPi) | C | Arduino-like Wiring API for Raspberry Pi | Deprecated by author; alternatives exist |
| [RPi.GPIO](https://pypi.org/project/RPi.GPIO/) | Python | Basic GPIO access for Raspberry Pi | Low-level; basis for other libraries |
| [smbus2](https://github.com/kplindegaard/smbus2) | Python | SMBus/I²C user-space library | Drop-in replacement for `smbus` |
| [spidev](https://github.com/doceme/py-spidev) | Python | SPI user-space library via `/dev/spidev` | Uses Python C extension |
| [Adafruit CircuitPython (Blinka)](https://github.com/adafruit/Adafruit_Blinka) | Python | CircuitPython compatibility layer on Linux SBCs | Enables 300+ CircuitPython drivers on Pi |
| [pigpiod](http://abyz.me.uk/rpi/pigpio/pigpiod.html) | — | GPIO daemon providing socket interface | Supports I²C, SPI, serial, PWM |

### Python

| Library | Purpose | Repository |
|---------|---------|------------|
| [pyserial](https://github.com/pyserial/pyserial) | Serial port (UART) communication | [github.com/pyserial/pyserial](https://github.com/pyserial/pyserial) |
| [smbus2](https://github.com/kplindegaard/smbus2) | I²C/SMBus access via `/dev/i2c-*` | [github.com/kplindegaard/smbus2](https://github.com/kplindegaard/smbus2) |
| [spidev](https://github.com/doceme/py-spidev) | SPI access via `/dev/spidev` | [github.com/doceme/py-spidev](https://github.com/doceme/py-spidev) |
| [Adafruit CircuitPython Libraries](https://github.com/adafruit/Adafruit_CircuitPython_Bundle) | 300+ sensor drivers (BME280, MPU6050, etc.) | [github.com/adafruit/Adafruit_CircuitPython_Bundle](https://github.com/adafruit/Adafruit_CircuitPython_Bundle) |
| [python-evdev](https://github.com/gvalkov/python-evdev) | Read input devices (includes some sensor inputs) | [github.com/gvalkov/python-evdev](https://github.com/gvalkov/python-evdev) |
| [psutil](https://github.com/giampaolo/psutil) | System/hardware sensor info (CPU temp, battery, fans) | [github.com/giampaolo/psutil](https://github.com/giampaolo/psutil) |
| [OpenBCI_Python](https://github.com/OpenBCI/OpenBCI_Python) | EEG/EMG/EKG data from OpenBCI boards | [github.com/OpenBCI/OpenBCI_Python](https://github.com/OpenBCI/OpenBCI_Python) |
| [PyVISA](https://github.com/pyvisa/pyvisa) | Control test instruments (multimeters, scopes) via GPIB/USB | [github.com/pyvisa/pyvisa](https://github.com/pyvisa/pyvisa) |

### ROS / Robotics

| Package | Sensor Type | Repository |
|---------|-------------|------------|
| [robot_localization](http://wiki.ros.org/robot_localization) | IMU, GPS, odometry fusion | [github.com/cra-ros-pkg/robot_localization](https://github.com/cra-ros-pkg/robot_localization) |
| [imu_tools](http://wiki.ros.org/imu_tools) | IMU visualization and filtering | [github.com/ccny-ros-pkg/imu_tools](https://github.com/ccny-ros-pkg/imu_tools) |
| [urg_node](http://wiki.ros.org/urg_node) | Hokuyo URG/UTM LIDAR | [github.com/ros-drivers/urg_node](https://github.com/ros-drivers/urg_node) |
| [velodyne](http://wiki.ros.org/velodyne) | Velodyne LIDAR | [github.com/ros-drivers/velodyne](https://github.com/ros-drivers/velodyne) |
| [camera_info_manager](http://wiki.ros.org/camera_info_manager) | Camera calibration data | [github.com/ros-perception/image_common](https://github.com/ros-perception/image_common) |
| [DepthAI](https://github.com/luxonis/depthai-core) | OAK AI cameras (stereo depth + NN) | [github.com/luxonis/depthai-core](https://github.com/luxonis/depthai-core) |
| [realsense-ros](https://github.com/IntelRealSense/realsense-ros) | Intel RealSense depth cameras | [github.com/IntelRealSense/realsense-ros](https://github.com/IntelRealSense/realsense-ros) |
| [xsens_mti_ros_node](https://github.com/xsens/xsens_mti_ros_node) | Xsens MTi IMU/AHRS | [github.com/xsens/xsens_mti_ros_node](https://github.com/xsens/xsens_mti_ros_node) |
| [nmea_navsat_driver](http://wiki.ros.org/nmea_navsat_driver) | GPS NMEA parsing | [github.com/ros-drivers/nmea_navsat_driver](https://github.com/ros-drivers/nmea_navsat_driver) |
| [pointcloud_to_laserscan](http://wiki.ros.org/pointcloud_to_laserscan) | 3D to 2D conversion | [github.com/ros-perception/pointcloud_to_laserscan](https://github.com/ros-perception/pointcloud_to_laserscan) |
| [laser_filters](http://wiki.ros.org/laser_filters) | LIDAR filter processing | [github.com/ros-perception/laser_filters](https://github.com/ros-perception/laser_filters) |
| [imu_complementary_filter](http://wiki.ros.org/imu_complementary_filter) | Complementary filter for IMU | [github.com/ccny-ros-pkg/imu_complementary_filter](https://github.com/ccny-ros-pkg/imu_complementary_filter) |
| [sensor_filters](http://wiki.ros.org/sensor_filters) | Generic sensor filter chain | [github.com/ros-perception/sensor_filters](https://github.com/ros-perception/sensor_filters) |
| [diagnostic_aggregator](http://wiki.ros.org/diagnostic_aggregator) | Hardware diagnostics aggregation | [github.com/ros/diagnostics](https://github.com/ros/diagnostics) |
| [phidgets](http://wiki.ros.org/phidgets) | Phidgets sensor drivers | [github.com/ros-drivers/phidgets_drivers](https://github.com/ros-drivers/phidgets_drivers) |
| [wiimote](http://wiki.ros.org/wiimote) | Nintendo Wiimote sensors | [github.com/ros-drivers/wiimote](https://github.com/ros-drivers/wiimote) |

---

## Communication Protocols

### Protocol Specifications

| Protocol | Type | Max Speed | Max Devices | Bus Length | Notes |
|----------|------|-----------|-------------|------------|-------|
| I²C | Synchronous serial, master-slave | 3.4 MHz (Hs-mode) | 112 (7-bit address) | ~1 m; up to 30 m with bus extenders | Two-wire (SDA, SCL); pull-up resistors on each line |
| SPI | Synchronous serial, full-duplex master-slave | 50+ MHz | Limited by CS pins | ~1 m (board-level) | Four-wire minimum (MOSI, MISO, SCK, CS); no addressing |
| UART | Asynchronous serial, point-to-point | 1–4 Mbps (typical) | 2 (TX↔RX) | ~15 m (RS-232); 1200 m (RS-485) | No clock; requires agreed baud rate |
| OneWire | Asynchronous, half-duplex | 16.3 kbps | ~75 per bus | ~300 m; longer with extenders | Single data line + ground; parasitic power possible |
| CAN bus | Differential serial, multi-master | 1 Mbps (CAN 2.0) | 110+ (practical limit) | 40 m at 1 Mbps; 6 km at 50 kbps | ISO 11898; fault-tolerant |
| Modbus RTU | Serial (RS-485), master-slave | 19.2 kbps–115.2 kbps | 247 nodes | 1200 m (RS-485) | Application layer protocol over serial |
| Modbus TCP | Ethernet, client-server | 100 Mbps+ | Limited by network | Ethernet limits | Modbus ADU over TCP port 502 |
| PWM | Digital signal, duty-cycle encoded | — | 1 per pin | Short (board-level) | Used for distance (HC-SR04 echo), servo position, fan speed |
| SDI-12 | Asynchronous serial | 1200 bps | 10+ per bus | 60 m | Single data line |
| 4–20 mA current loop | Analog current | — | 1 per loop | 1000+ m | Noise-immune; self-powered |

### Bus Tools & Utilities

| Tool | Protocol | Platform | Function |
|------|----------|----------|----------|
| [i2c-tools](https://i2c.wiki.kernel.org/index.php/I2C_Tools) | I²C | Linux | `i2cdetect`, `i2cget`, `i2cset`, `i2cdump` — user-space I²C bus operations |
| [spi-tools](https://github.com/cpb-/spi-tools) | SPI | Linux | `spi-config`, `spi-pipe` — configure and transfer data via `/dev/spidev` |
| [can-utils](https://github.com/linux-can/can-utils) | CAN | Linux | `candump`, `cansend`, `canplayer`, `candecode` — SocketCAN user-space tools |
| [python-can](https://python-can.readthedocs.io/) | CAN | Cross-platform | Python CAN bus library (SocketCAN, PCAN, IXXAT, Vector backends) |
| [libmodbus](https://libmodbus.org/) | Modbus RTU/TCP | C library | Modbus client/server library; supports RTU, ASCII, TCP modes |
| [pymodbus](https://github.com/pymodbus-dev/pymodbus) | Modbus RTU/TCP | Python | Full Modbus protocol stack; client and server implementations |
| [OWFS](http://owfs.org/) | OneWire | Linux | Filesystem interface for OneWire devices; exposes sensors as `/sys` entries |
| [digitemp](http://www.digitemp.com/) | OneWire | Linux, Windows | Command-line tool for DS18B20/DS18S20 temperature reading |
| [modpoll](https://www.modbusdriver.com/modpoll.html) | Modbus RTU/TCP | Cross-platform | Command-line Modbus master simulator |
| [QModBus](https://sourceforge.net/projects/qmodbus/) | Modbus RTU/TCP | Windows, Linux | Qt-based Modbus master test application |
| [socketcan-utils](https://www.kernel.org/doc/html/latest/networking/can.html) | CAN | Linux | Kernel-level CAN networking; `ip link set can0 up type can bitrate 500000` |
| [cantact](https://cantact.io/) | CAN | Cross-platform | Open-source USB-to-CAN adapter with Python/C++ API |
| [SavvyCAN](https://www.savvycan.com/) | CAN | Cross-platform | CAN bus analysis and reverse engineering tool |
| [QModMaster](https://github.com/thiseldo/QModMaster) | Modbus RTU/TCP | Linux, Windows | Qt-based Modbus master application |
| [RS-485 HAT (Raspberry Pi)](https://www.waveshare.com/rs485-can-hat.htm) | RS-485/CAN | Raspberry Pi | Hardware interface for industrial sensor buses |

### Protocol Analyzers

| Tool | Type | Price | Protocols | Notes |
|------|------|-------|-----------|-------|
| [Saleae Logic](https://www.saleae.com/) | USB logic analyzer | Commercial ($109–$599) | I²C, SPI, UART, CAN, SWD, JTAG | Protocol analyzers built into software; 24 MHz sample rate (Logic 8) |
| [sigrok/PulseView](https://sigrok.org/) | Open-source logic analyzer suite | Free | 300+ protocol decoders including I²C, SPI, UART, CAN | Supports 60+ hardware devices; cross-platform |
| [DSView](https://github.com/DreamSourceLab/DSView) | Open-source logic analyzer | Free (with DSLogic hardware) | I²C, SPI, UART, CAN, 1-Wire | Qt-based; fork of sigrok |
| [Kingst VIS](https://www.goldenkingst.com/) | USB logic analyzer software | Free (with Kingst hardware) | I²C, SPI, UART, CAN | Chinese manufacturer; affordable hardware ($10–$50) |
| [Total Phase Beagle](https://www.totalphase.com/products/beagle-i2c-spi/) | I²C/SPI protocol analyzer | Commercial ($599–$1899) | I²C, SPI, MDIO, I3C | Bus monitoring with real-time decode; non-intrusive |
| [Total Phase Aardvark](https://www.totalphase.com/products/aardvark/) | SPI/I²C host adapter | Commercial ($399) | I²C, SPI | Program I²C/SPI devices from PC; not a passive analyzer |
| [24 MHz USB Logic Analyzer](https://www.aliexpress.com/w/wholesale-usb-logic-analyzer-24mhz.html) | Clone of Saleae Logic 8 | ~$5–$15 | I²C, SPI, UART (via sigrok); uses Cypress FX2 chip |

---

## Sensor Types

### Temperature & Humidity

| Sensor | Range | Accuracy | Interface | Notes |
|--------|-------|----------|-----------|-------|
| [DS18B20](https://www.analog.com/en/products/ds18b20.html) | −55°C to +125°C | ±0.5°C (−10°C to +85°C) | OneWire | 12-bit resolution; waterproof versions available; unique 64-bit ROM |
| [DHT22 / AM2302](https://www.digikey.com/en/products/detail/aosong-guangzhou-electronics-co-ltd/am2302/3733468) | −40°C to +80°C, 0–100% RH | ±0.5°C, ±2% RH | Single-wire | 14-bit resolution; slow sample rate (0.5 Hz) |
| [BME280](https://www.bosch-sensortec.com/products/environmental-sensors/humidity-sensors-bme280/) | −40°C to +85°C, 0–100% RH, 300–1100 hPa | ±1°C, ±3% RH, ±1 hPa | I²C, SPI | Temperature, humidity, pressure in one package |
| [SHT31](https://www.sensirion.com/en/environmental-sensors/humidity-sensors/digital-humidity-sensors-for-accurate-measurements/) | −40°C to +125°C, 0–100% RH | ±0.3°C, ±2% RH | I²C | Sensirion's accuracy class; 100 ms measurement time |
| [SHT40](https://www.sensirion.com/en/environmental-sensors/humidity-sensors/digital-humidity-sensors-for-accurate-measurements/sht40/) | −40°C to +125°C, 0–100% RH | ±0.2°C, ±1% RH | I²C | Pin-compatible with SHT31; uses different command set |
| [SHT85](https://www.sensirion.com/en/environmental-sensors/humidity-sensors/digital-humidity-sensors-for-accurate-measurements/sht85/) | −40°C to +125°C, 0–100% RH | ±0.1°C, ±1% RH | I²C | Reflow solderable |
| [AHT20/AHT21](https://www.aosong.com/en/products-57.html) | −40°C to +85°C, 0–100% RH | ±0.3°C, ±2% RH | I²C | Aosong (same manufacturer as DHT) |
| [MCP9808](https://www.microchip.com/en-us/product/MCP9808) | −40°C to +125°C | ±0.25°C (typical) | I²C | 13-bit resolution; programmable alert output |
| [TMP117](https://www.ti.com/product/TMP117) | −55°C to +150°C | ±0.1°C (−20°C to +50°C) | I²C | Used in medical devices |
| [MLX90614](https://www.melexis.com/en/product/MLX90614) | −40°C to +125°C (object), −40°C to +85°C (ambient) | ±0.5°C (body temp range) | I²C (PWM optional) | Non-contact IR thermometer; 10-bit ADC |
| [LM35](https://www.ti.com/product/LM35) | −55°C to +150°C | ±0.5°C (at 25°C) | Analog (10 mV/°C) | Linear output; requires ADC |
| [MAX31865](https://www.analog.com/en/products/max31865.html) | Depends on RTD (PT100: −200°C to +850°C) | Depends on RTD class | SPI | RTD-to-digital converter; supports PT100/PT1000 |
| [MAX6675](https://www.analog.com/en/products/max6675.html) | 0°C to +1024°C (K-type thermocouple) | ±3°C (0°C to +700°C) | SPI | K-type thermocouple amplifier with 12-bit ADC |
| [AM2320](https://www.aosong.com/en/products-58.html) | −40°C to +80°C, 0–99.9% RH | ±0.5°C, ±3% RH | I²C | AOSUNG; I²C interface |

### Pressure & Barometric

| Sensor | Range | Accuracy | Interface | Notes |
|--------|-------|----------|-----------|-------|
| [BMP280](https://www.bosch-sensortec.com/products/environmental-sensors/pressure-sensors/bmp280/) | 300–1100 hPa | ±1 hPa (950–1050 hPa, 25°C) | I²C, SPI | Altitude resolution ~0.17 m |
| [BMP388](https://www.bosch-sensortec.com/products/environmental-sensors/pressure-sensors/bmp388/) | 300–1250 hPa | ±0.5 Pa (~±4 cm altitude) | I²C, SPI | 3.4 μA at 1 Hz; altimeter reference |
| [BMP390](https://www.bosch-sensortec.com/products/environmental-sensors/pressure-sensors/bmp390/) | 300–1250 hPa | ±0.25 Pa (relative) | I²C, SPI | Same package as BMP388; different noise characteristics |
| [LPS22HB](https://www.st.com/en/mems-and-sensors/lps22hb.html) | 260–1260 hPa | ±0.025 hPa (relative) | I²C, SPI | Waterproof (IP68-rated package); 1 Hz to 200 Hz ODR |
| [LPS28DFW](https://www.st.com/en/mems-and-sensors/lps28dfw.html) | 260–1260 hPa | ±0.5 Pa RMS | I²C, SPI | Waterproof up to 100 m water depth; for wearables |
| [DPS310](https://www.infineon.com/cms/en/product/sensor/pressure-sensors/pressure-sensors-for-iot/dps310/) | 300–1200 hPa | ±0.002 hPa (relative) | I²C, SPI | 24-bit ADC; 64x oversampling |
| [MS5611](https://www.te.com/usa-en/product-CAT-BLPS0037.html) | 10–1200 mbar | ±1.5 mbar (0°C to +50°C) | I²C, SPI | 24-bit ADC; used in drones/altimeters |
| [MPX5010](https://www.nxp.com/products/sensors/pressure-sensors/pressure-sensors-for-consumer-and-computer-applications/0-10-kpa-gage/10-kpa-gage-pressure-sensor:MPX5010) | 0–10 kPa | ±5% full scale | Analog | Piezoresistive; single supply; for low-pressure applications |

### Gas & Air Quality

| Sensor | Target | Range | Interface | Notes |
|--------|--------|-------|-----------|-------|
| [BME680](https://www.bosch-sensortec.com/products/environmental-sensors/gas-sensors-bme680/) | VOC (gas resistance) | 1 kΩ–1000 kΩ | I²C, SPI | Integrated temperature, humidity, pressure, gas; IAQ output via BSEC library |
| [BME688](https://www.bosch-sensortec.com/products/environmental-sensors/gas-sensors-bme688/) | VOC (gas resistance) | 1 kΩ–1000 kΩ | I²C, SPI | AI-supported gas identification via BSEC 2.0 |
| [CCS811](https://ams-osram.com/products/sensor-solution-ics/gas-sensor/ccs811) | TVOC, eCO₂ | TVOC: 0–1187 ppb; eCO₂: 400–8192 ppm | I²C | Integrated MCU; requires burn-in (48 hours) |
| [SGP30](https://www.sensirion.com/en/environmental-sensors/gas-sensors/multi-pixel-gas-sensors/sgp30/) | TVOC, eCO₂ | TVOC: 0–60000 ppb; eCO₂: 400–60000 ppm | I²C | Multi-pixel MOX; baseline tracking |
| [SGP40](https://www.sensirion.com/en/environmental-sensors/gas-sensors/multi-pixel-gas-sensors/sgp40/) | VOC index | VOC index: 0–500 | I²C | VOC index output; operates without external MCU |
| [SCD30](https://www.sensirion.com/en/environmental-sensors/co2-sensors/ndir-co2-sensors/scd30/) | CO₂ (NDIR) | 400–10000 ppm | I²C, UART | NDIR technology; includes temperature and humidity |
| [SCD40/SCD41](https://www.sensirion.com/en/environmental-sensors/co2-sensors/ndir-co2-sensors/scd4x/) | CO₂ (NDIR) | 400–2000 ppm | I²C | Photoacoustic NDR; SCD41 extends to 4000 ppm |
| [ENS160](https://www.sciosense.com/products/environmental-sensors/ens160/) | TVOC, eCO₂, AQI | TVOC: 0–65072 ppb; eCO₂: 400–65535 ppm | I²C, SPI | ScioSense; standalone operation; 5000 h lifetime |
| [PMS5003](https://www.plantower.com/en/?p=304) | PM1.0, PM2.5, PM10 | 0–500 μg/m³ | UART | Plantower; laser scattering; 1 L/min airflow |
| [SDS011](https://inovafitness.com/en/product/air-quality-sensor-module-sds011/) | PM2.5, PM10 | 0–999.9 μg/m³ | UART, PWM | Nova Fitness; ±15% accuracy |
| [PMSA003I](https://www.plantower.com/en/?p=304) | PM1.0, PM2.5, PM10 | 0–500 μg/m³ | I²C, UART | Plantower; same sensing principle as PMS5003; smaller form factor |
| [SPS30](https://www.sensirion.com/en/environmental-sensors/particulate-matter-sensors/sps30/) | PM1.0, PM2.5, PM4, PM10 | 0–1000 μg/m³ | I²C, UART | Sensirion; laser scattering; 0.1 μm to 10 μm; self-cleaning |
| [SM-UART-04L](https://www.winsen-sensor.com/sm-uart-04l.html) | PM2.5 | 0–999 μg/m³ | UART | Winsen; electrochemical; low power |
| [MQ-2](https://www.parallax.com/product/28051) | LPG, i-butane, propane, smoke, H₂ | 300–10000 ppm (LPG) | Analog | Metal oxide semiconductor; requires heater (5V) |
| [MQ-135](https://www.parallax.com/product/28052) | NH₃, NOx, alcohol, benzene, smoke, CO₂ | 10–1000 ppm | Analog | Air quality sensor; sensitive to multiple gases |
| [MQ-7](https://www.pololu.com/product/2806) | Carbon monoxide (CO) | 20–2000 ppm | Analog | Metal oxide; 5V heater; requires 1.8V bias for sensor voltage |
| [MQ-303A](https://www.pololu.com/product/2812) | Alcohol, smoke | 50–5000 ppm | Analog | Low heater voltage (1.5V); for portable devices |
| [ZE08-CH₂O](https://www.winsen-sensor.com/sensors/formaldehyde-sensor/ze08-ch2o.html) | Formaldehyde (CH₂O) | 0–5 ppm | UART, analog, PWM | Winsen; electrochemical; ±0.05 ppm |
| [ME3-C2H5](https://www.winsen-sensor.com/sensors/alcohol-gas-sensor/me3-c2h5.html) | Ethanol | 0–500 ppm | Analog | Electrochemical; 6-series electrochemical sensor with built-in amplifier |
| [4 Series electrochemical sensors](https://www.winsen-sensor.com/sensors/) | O₂, CO, H₂S, NH₃, CL₂, etc. | Various | Analog | Winsen; 4-series industrial gas sensors; requires amplifier board |
| [MiCS-6814](https://www.sgxsensortech.com/products/mics-6814/) | NH₃, NO₂, CO | NO₂: 0.05–5 ppm; NH₃: 1–500 ppm | Analog | ams SGX; 3-channel MOX sensor; includes CO prefilter

### Motion & Orientation (IMU)

| Sensor | Axes | Components | Interface | Notes |
|--------|------|------------|-----------|-------|
| [MPU6050](https://www.invensense.com/products/motion-tracking/6-axis/mpu-6050/) | 6 | 3-axis gyro + 3-axis accelerometer | I²C (400 kHz) | 16-bit ADC; DMP (Digital Motion Processor) for sensor fusion |
| [MPU9250](https://www.invensense.com/products/motion-tracking/9-axis/mpu-9250/) | 9 | 3-axis gyro + 3-axis accelerometer + 3-axis magnetometer (AK8963) | I²C, SPI | AK8963 magnetometer via internal I²C passthrough |
| [ICM-20948](https://www.tdk-electronics.tdk.com/en/530644/products/product-catalog/inertial-sensors/icm-20948) | 9 | 3-axis gyro + 3-axis accelerometer + 3-axis magnetometer (AK09918) | I²C, SPI | 9-axis; AK09918 magnetometer |
| [BMI160](https://www.bosch-sensortec.com/products/motion-sensors/imus/bmi160/) | 6 | 3-axis gyro + 3-axis accelerometer | I²C, SPI | Low power (850 μA gyro, 410 μA accel); step counter built-in |
| [BMI323](https://www.bosch-sensortec.com/products/motion-sensors/imus/bmi323/) | 6 | 3-axis gyro + 3-axis accelerometer | I²C, SPI | Integrated FIFO; AIROC™ features |
| [BNO055](https://www.bosch-sensortec.com/products/smart-sensors/bno055/) | 9 | Accelerometer + gyro + magnetometer + sensor fusion on-chip | I²C, UART | Outputs absolute orientation (quaternion, Euler angles); no external fusion needed |
| [BNO080/BNO085](https://www.ceva-dsp.com/product/bno080/) | 9 | Accelerometer + gyro + magnetometer + Hillcrest sensor fusion | I²C, SPI, UART | Hillcrest sensor fusion on-chip; reports rotation vector, game rotation, gravity |
| [LSM6DSO](https://www.st.com/en/mems-and-sensors/lsm6dso.html) | 6 | 3-axis gyro + 3-axis accelerometer | I²C, SPI | ST "always-on 3D" accelerometer + gyro; machine learning core |
| [LSM9DS1](https://www.st.com/en/mems-and-sensors/lsm9ds1.html) | 9 | 3-axis gyro + 3-axis accelerometer + 3-axis magnetometer | I²C, SPI | ST 9-axis IMU |
| [ADXL345](https://www.analog.com/en/products/adxl345.html) | 3 | 3-axis accelerometer (±2/±4/±8/±16 g) | I²C, SPI | 13-bit resolution; tap/double-tap detection; free-fall detection |
| [LIS3DH](https://www.st.com/en/mems-and-sensors/lis3dh.html) | 3 | 3-axis accelerometer (±2/±4/±8/±16 g) | I²C, SPI | Ultra-low-power (2 μA); 10-bit to 12-bit; embedded FIFO |
| [HMC5883L](https://www.aliexpress.com/w/wholesale-hmc5883l.html) | 3 | 3-axis magnetometer (compass) | I²C | 12-bit; ±1.3–8.1 Gauss; widely cloned (QMC5883L is clone) |
| [QMC5883L](https://components101.com/ic/qmc5883l-datasheet) | 3 | 3-axis magnetometer | I²C | HMC5883L clone; common in cheap modules |
| [IST8310](https://www.wch-ic.com/products/IST8310.html) | 3 | 3-axis magnetometer | I²C | Integrated with some IMU modules |
| [MMC5603NJ](https://www.memsic.com/products/e-compass/mmc5603nj) | 3 | 3-axis magnetometer | I²C | MEMSIC; 18-bit resolution; automotive-grade |
| [AK8963](https://www.akm.com/akm/en/product/sensor/geomagnetic/ak8963/) | 3 | 3-axis magnetometer | I²C | Asahi Kasei; used in MPU9250/MPU6500; 16-bit |
| [RM3100](https://www.memsic.com/products/rm3100) | 3 | 3-axis magnetometer | I²C | MEMSIC; Anisotropic Magnetoresistive (AMR); higher sensitivity than Hall effect |
| [FXOS8700](https://www.nxp.com/products/sensors/motion-sensors/accelerometers/fxos8700cq) | 6 | 3-axis accelerometer + 3-axis magnetometer | I²C | NXP; integrated 9-DoF; ±2/±4/±8 g accelerometer |
| [LSM303AGR](https://www.st.com/en/mems-and-sensors/lsm303agr.html) | 6 | 3-axis accelerometer + 3-axis magnetometer | I²C | ST; ultra-low power; ±2/±4/±8/±16 g accelerometer |
| [ISM330DHCX](https://www.st.com/en/mems-and-sensors/ism330dhcx.html) | 6 | 3-axis gyro + 3-axis accelerometer | I²C, SPI | ST; industrial IMU; always-on; machine learning core; 1.5 mA |
| [BMI270](https://www.bosch-sensortec.com/products/motion-sensors/imus/bmi270/) | 6 | 3-axis gyro + 3-axis accelerometer | I²C, SPI | Bosch; gesture and context recognition; integrated AI |
| [IAM-20680](https://www.invensense.com/products/motion-tracking/6-axis/iam-20680/) | 6 | 3-axis gyro + 3-axis accelerometer | I²C | TDK InvenSense; automotive-grade; ±125/±250/±500/±1000/±2000 dps |
| [ICM-42688-P](https://www.tdk-electronics.tdk.com/en/p.z/gyro-sensors/icm-42688-p) | 6 | 3-axis gyro + 3-axis accelerometer | I²C, SPI | TDK; high-performance; ±2/±4/±8/±16 g; ±125 to ±2000 dps |
| [ICM-42605](https://www.tdk-electronics.tdk.com/en/p.z/gyro-sensors/icm-42605) | 6 | 3-axis gyro + 3-axis accelerometer | I²C, SPI | TDK; previous generation; similar specs to ICM-42688-P |
| [BMI055](https://www.bosch-sensortec.com/products/motion-sensors/imus/bmi055/) | 6 | 3-axis gyro + 3-axis accelerometer | I²C, SPI | Bosch; compact package; discontinued but still available |

### Light & Optical

| Sensor | Type | Range | Interface | Notes |
|--------|------|-------|-----------|-------|
| [BH1750](https://rohmfs-usa.com/en/products/datablock/datasheet/common/howtoUse/sensor/sh/howto_use_optical_sensor_ic_e.pdf) | Ambient light (lux) | 1–65535 lx | I²C | 16-bit ADC; spectral response ≈ human eye |
| [TSL2561](https://ams.com/tsl2561) | Ambient light (lux) | 0.1–40000 lx | I²C | Dual-channel (visible + IR); 16-bit |
| [TSL2591](https://ams.com/tsl25911) | Ambient light (lux) | 188 μlx–88000 lx | I²C | High dynamic range; 600M:1 range |
| [VEML7700](https://www.vishay.com/docs/84286/veml7700.pdf) | Ambient light (lux) | 0–120000 lx | I²C | Vishay; 16-bit; low power consumption |
| [OPT3001](https://www.ti.com/product/OPT3001) | Ambient light (lux) | 0.01–83000 lx | I²C | TI; 23-bit effective; matches human eye response |
| [AS7341](https://ams.com/as7341) | Spectral (11-channel) | 380–1000 nm | I²C | ams OSRAM; visible light spectrum analysis; flicker detection |
| [MLX90614](https://www.melexis.com/en/product/MLX90614) | IR thermometer | −40°C to +125°C | I²C | Non-contact temperature; 10-bit ADC |
| [MLX90640](https://www.melexis.com/en/product/MLX90640) | IR thermal array (32×24) | −40°C to +300°C | I²C (up to 1 MHz) | 768 pixels; up to 64 Hz frame rate |
| [AMG8833 Grid-EYE](https://www.panasonic.com/global/business/industrial/devices/sensors/thermal-array.html) | IR thermal array (8×8) | 0°C to +80°C | I²C | Panasonic; 64 pixels; 10 Hz frame rate |
| [TEMPer1F](https://github.com/edorfaus/TEMPered) | USB temperature sensor | −10°C to +85°C | USB HID | Microdia USB thermometer; works with `tempered` on Linux |
| [APDS9960](https://ams.com/apds-9960) | Gesture + ambient light + proximity | — | I²C | Broadcom/ams OSRAM; gesture recognition; RGB and clear channel |
| [VCNL4040](https://www.vishay.com/docs/84274/vcnl4040.pdf) | Proximity + ambient light | 0–20 cm (proximity), 0–16777 lx | I²C | Vishay; IR emitter + photodiode; interrupts on threshold |
| [LTR-329ALS-01](https:// Liteon.com/product/LTR-329ALS-01) | Ambient light | 0.01–64k lx | I²C | LiteOn; dual photodiodes; 22-bit |
| [ISL29020](https://www.intersil.com/en/products/ISL29020.html) | Ambient light | 0.001–10k lx | I²C | Intersil/Renesas; 16-bit |
| [Si1145](https://www.silabs.com/sensors/optical/si1145) | UV index + ambient light + proximity | UV 0–11 index | I²C | Silicon Labs; IR, visible, UV sensing |
| [MAX44009](https://www.analog.com/en/products/max44009.html) | Ambient light | 0.045–188,000 lx | I²C | Maxim; 22-bit; ultra-low power (0.65 μA) |
| [OPT101](https://www.ti.com/product/OPT101) | Photodiode + transimpedance amp | — | Analog | TI; integrated photodiode and amplifier; single supply |
| [TEMPerED](https://github.com/edorfaus/TEMPered) | USB temperature sensor | −40°C to +85°C | USB HID | Various TEMPer USB dongles; uses `tempered` driver |

### Distance & Proximity

| Sensor | Type | Range | Accuracy | Interface | Notes |
|--------|------|-------|----------|-----------|-------|
| [HC-SR04](https://www.electroschematics.com/hc-sr04-datasheet/) | Ultrasonic | 2–400 cm | ±3 mm | Digital trigger/echo | 5V operation; 40 kHz ultrasonic |
| [VL53L0X](https://www.st.com/en/imaging-and-photonics-solutions/vl53l0x.html) | Time-of-Flight (IR laser) | 30–2000 mm | ±3% (at 1 m) | I²C | ST; 940 nm VCSEL; up to 50 Hz |
| [VL53L1X](https://www.st.com/en/imaging-and-photonics-solutions/vl53l1x.html) | Time-of-Flight (IR laser) | 40–4000 mm | ±3% (at 1 m) | I²C | 4 m range; 50 Hz; programmable ROI |
| [VL6180X](https://www.st.com/en/imaging-and-photonics-solutions/vl6180x.html) | Time-of-Flight + ambient light | 0–10 mm (ranging), 0.5–65535 lux (ALS) | ±1 mm | I²C | Designed for smartphone proximity detection |
| [TFMini-Plus](https://www.benewake.com/en/product/43.html) | LiDAR (IR laser) | 0.1–12 m | ±5 cm (at 3 m) | UART, I²C | Benewake; 100 Hz measurement rate; 650 nm laser |
| [LiDAR-Lite v3/v4](https://www.garmin.com/en-US/innovations/lidar-lite/) | LiDAR (IR laser) | Up to 40 m (v4) | ±5 cm | I²C, PWM | Garmin/LEDAR; used in drones and robotics |
| [GP2Y0A21YK](https://sharp-world.com/products/device/lineup/selection/optical/psd/) | Infrared (PSD) | 10–80 cm | — | Analog (voltage) | Sharp; position-sensitive detector; non-linear output |
| [GP2Y0A02YK](https://sharp-world.com/products/device/lineup/selection/optical/psd/) | Infrared (PSD) | 20–150 cm | — | Analog (voltage) | Sharp; longer range version |
| [GP2Y0AF30X](https://sharp-world.com/products/device/lineup/selection/optical/psd/) | Infrared (PSD) | 4–30 cm | — | Analog (voltage) | Sharp; short-range high resolution |
| [SRF05](https://www.robot-electronics.co.uk/srf05-range-finder) | Ultrasonic | 1–400 cm | ±1% | Digital trigger/echo | Robot Electronics; 5V; compatible with HC-SR04 code |
| [SRF08](https://www.robot-electronics.co.uk/srf08-range-finder) | Ultrasonic | 3–600 cm | ±3 cm | I²C | Robot Electronics; includes light sensor (Lux); 43 kHz |
| [SRF10](https://www.robot-electronics.co.uk/srf10-range-finder) | Ultrasonic | 4–600 cm | ±1 cm | I²C | Robot Electronics; 40 kHz; 5V supply |
| [MaxBotix I2CXL-MaxSonar](https://www.maxbotix.com/) | Ultrasonic | 20–765 cm | 1-inch resolution | UART, PWM, analog | MaxBotix; industrial-grade; temperature-compensated |
| [Garmin LIDAR-Lite v3](https://www.garmin.com/en-US/innovations/lidar-lite/) | LiDAR (IR laser) | 0–40 m | ±2.5 cm | I²C, PWM | Garmin; 900 mW peak power; 100 Hz |
| [Garmin LIDAR-Lite v4](https://www.garmin.com/en-US/innovations/lidar-lite/) | LiDAR (IR laser) | 0–10 m | ±1 cm | I²C | Garmin; smaller; lower power than v3; 30 Hz |
| [RPLIDAR A1](https://www.slamtec.com/en/lidar) | 2D LiDAR (laser) | 0.15–12 m | ±1% | UART | Slamtec; 360° scanning; 8k Hz sample rate |
| [RPLIDAR A2](https://www.slamtec.com/en/lidar) | 2D LiDAR (laser) | 0.15–18 m | ±1% | UART | Slamtec; 360°; 12 Hz (A2M8); 16 Hz (A2M12) |
| [YDLIDAR X2](https://www.ydlidar.com/products/x2) | 2D LiDAR (laser) | 0.1–10 m | ±2 cm | UART | YDLIDAR; 360° scanning |
| [UExtension](https://cdn-shop.adafruit.com/datasheets/URM37.pdf) | Ultrasonic | 4–500 cm | 1 cm | UART, PWM, I²C | DFRobot; includes temperature compensation; 40 kHz |

### Current, Voltage & Power

| Sensor | Type | Range | Interface | Notes |
|--------|------|-------|-----------|-------|
| [ACS712](https://www.allegromicro.com/en/products/sense/current-sensor-ics/zero-to-100-amp/acs712) | Hall-effect current | ±5 A / ±20 A / ±30 A variants | Analog (185/100/66 mV/A) | Allegro; 2.1 kV RMS isolation; 80 kHz bandwidth |
| [ACS723](https://www.allegromicro.com/en/products/sense/current-sensor-ics/zero-to-100-amp/acs723) | Hall-effect current | ±5 A to ±50 A | Analog (400/200/100/80 mV/A) | Allegro; 2.1 kV RMS isolation |
| [INA219](https://www.ti.com/product/INA219) | Shunt voltage + bus voltage | 0–26 V bus; ±320 mV shunt | I²C | TI; 12-bit ADC; calculates power; programmable calibration |
| [INA226](https://www.ti.com/product/INA226) | Shunt voltage + bus voltage | 0–36 V bus; ±81.92 mV shunt | I²C | TI; 16-bit ADC |
| [INA260](https://www.ti.com/product/INA260) | Current, voltage, power (integrated shunt) | 0–36 V; ±15 A | I²C | TI; integrated shunt resistor; 0.6% current accuracy |
| [INA3221](https://www.ti.com/product/INA3221) | 3-channel shunt voltage + bus voltage | 0–26 V bus; ±163.84 mV shunt | I²C | TI; 3 simultaneous channels; used on Jetson carrier boards |
| [PZEM-004T](https://www.wemos.cc/en/latest/pzem/pzem-004t-v3.html) | AC voltage, current, power, energy, frequency, power factor | 80–260 V AC; 0–100 A | UART (Modbus) | Peacefair; 1% accuracy; used in energy monitoring |
| [PZEM-016](https://www.wemos.cc/en/latest/pzem/pzem-016.html) | AC current | 0–300 A | UART (Modbus) | Peacefair; external CT sensor; 1% accuracy |
| [PZEM-003](https://www.wemos.cc/en/latest/pzem/pzem-003.html) | AC current | 0–100 A | UART (Modbus) | Peacefair; 80 A CT included |
| [ADC121C021](https://www.ti.com/product/ADC121C021) | 12-bit ADC | 0–VDD | I²C | TI; auto-ranging; 1-channel; 188 kSPS |
| [ADC122S021](https://www.ti.com/product/ADC122S021) | 2-channel 12-bit ADC | 0–VDD | SPI | TI; dual channel; 100 kSPS |
| [MCP3421](https://www.microchip.com/en-us/product/MCP3421) | 18-bit ADC with PGA | ±2.048 V | I²C | Microchip; 18-bit; built-in PGA; 1, 2, 4, 8x gain |
| [MCP3426/7/8](https://www.microchip.com/en-us/product/MCP3426) | Multi-channel 18-bit ADC | ±2.048 V | I²C | Microchip; 2/4/8 channels; 18-bit resolution |
| [LTC2497](https://www.analog.com/en/products/ltc2497.html) | 24-bit ADC | ±Vref | I²C | Analog Devices; 16-channel; 730 SPS |
| [ADS1115](https://www.ti.com/product/ADS1115) | 4-channel 16-bit ADC | Depends on voltage divider/shunt | I²C | TI; programmable gain; for analog sensor reading |
| [MCP3008](https://www.microchip.com/en-us/product/MCP3008) | 8-channel 10-bit ADC | 0–VDD | SPI | Microchip; common with Raspberry Pi for analog sensors |
| [MCP3208](https://www.microchip.com/en-us/product/MCP3208) | 8-channel 12-bit ADC | 0–VDD | SPI | Microchip; SPI interface; 100 kSPS |
| [MCP3304](https://www.microchip.com/en-us/product/MCP3304) | 4-channel 13-bit ADC | 0–VDD | SPI | Microchip; differential; ±4.096 V range |
| [MAX11300](https://www.analog.com/en/products/max11300.html) | 12-bit ADC + 10-bit DAC + GPIO | Mixed-signal | SPI | Analog Devices; PIXI configurable; 20-channel |
| [MAX11410](https://www.analog.com/en/products/max11410.html) | 24-bit ADC | ±Vref | SPI | Analog Devices; 8-channel; 1.2 mW |
| [CS5463](https://www.cirrus.com/products/cs5463) | Energy measurement IC | 0–VRMS | SPI | Cirrus Logic; voltage, current, power, energy; 24-bit |
| [ADE7953](https://www.analog.com/en/products/ade7953.html) | Single-phase energy measurement | 0–0.5 V | I²C | Analog Devices; measures active/reactive/apparent energy |
| [AD7366/AD7367](https://www.analog.com/en/products/ad7366.html) | 16-bit ADC | ±Vref | SPI | Analog Devices; true RMS-to-DC conversion; 1.4 mW |

### Magnetic & Compass

| Sensor | Type | Range | Interface | Notes |
|--------|------|-------|-----------|-------|
| [HMC5883L](https://www.aliexpress.com/w/wholesale-hmc5883l.html) | 3-axis magnetometer | ±1.3–±8.1 Gauss | I²C | Honeywell; 12-bit; cloned as QMC5883L |
| [QMC5883L](https://components101.com/ic/qmc5883l-datasheet) | 3-axis magnetometer | ±2/±8 Gauss | I²C | HMC5883L clone; requires different library |
| [MMC5603NJ](https://www.memsic.com/products/e-compass/mmc5603nj) | 3-axis magnetometer | ±30 Gauss | I²C | MEMSIC; 18-bit resolution |
| [IST8310](https://www.wch-ic.com/products/IST8310.html) | 3-axis magnetometer | ±16 Gauss | I²C | Integrated with some IMU modules |

### GPS & GNSS

| Module | Constellations | Accuracy | Interface | Notes |
|--------|----------------|----------|-----------|-------|
| [u-blox NEO-M8N](https://www.u-blox.com/en/product/neo-m8-series) | GPS, GLONASS, Galileo, BeiDou | 2.0–2.5 m CEP | UART, I²C, SPI, USB | 72-channel; supports SBAS (WAAS, EGNOS, MSAS) |
| [u-blox NEO-M9N](https://www.u-blox.com/en/product/neo-m9-series) | GPS, GLONASS, Galileo, BeiDou | 1.5 m CEP | UART, I²C, SPI | 4 concurrent GNSS; low power (17.5 mW) |
| [u-blox ZED-F9P](https://www.u-blox.com/en/product/zed-f9p-module) | GPS, GLONASS, Galileo, BeiDou | 2 cm (RTK) | UART, USB, SPI | RTK (Real-Time Kinematic) capable; dual-frequency L1/L2 |
| [u-blox ZED-F9H](https://www.u-blox.com/en/product/zed-f9h-module) | GPS, GLONASS, Galileo, BeiDou, QZSS | 1.5 m CEP | UART, USB, SPI | High-precision; dual-frequency; RTK-ready |
| [u-blox CAM-M8Q](https://www.u-blox.com/en/product/cam-m8-series) | GPS, GLONASS, Galileo | 2.5 m CEP | UART | Concurrent GNSS; ceramic patch antenna |
| [ATGM336H](https://wiki.sipeed.com/hardware/en/maix/maix-io/maix-io-gps.html) | GPS, BeiDou, GLONASS | 2.5 m CEP | UART | Chinese module; B1 + L1 band |
| [NEO-6M](https://www.u-blox.com/en/product/neo-6) | GPS | 2.5 m CEP | UART | Ublox legacy module; widely available on breakout boards |
| [NEO-7M](https://www.u-blox.com/en/product/neo-7) | GPS, GLONASS | 2.5 m CEP | UART | 50+ channels |
| [NEO-M10S](https://www.u-blox.com/en/product/neo-m10-series) | GPS, GLONASS, Galileo | 1.5 m CEP | UART | u-blox M10 generation; low power |
| [Adafruit Ultimate GPS](https://www.adafruit.com/product/746) | GPS | 2.5 m CEP | UART | PA6H chip; 10 Hz update; battery-backed RAM |
| [ Grove GPS](https://www.seeedstudio.com/Grove-GPS-Module.html) | GPS | 2.5 m CEP | UART | Seeed; based on u-blox NEO-7M |
| [Beitian BE-220](https://www.beitian.com/) | GPS, GLONASS, Galileo | 2.5 m CEP | UART | Compatible with NEO-M8N protocols |
| [Quectel L76B](https://www.quectel.com/en/product/l76b) | GPS, GLONASS, BeiDou | 2.5 m CEP | UART | Multi-GNSS; 33 tracking channels |
| [Quectel L89](https://www.quectel.com/en/product/l89) | GPS, GLONASS, Galileo | 1.5 m CEP | UART | Smaller form factor |
| [SkyTraq S1315F](https://www.skytraq.com.tw/) | GPS, GLONASS, Galileo, BeiDou | 2.5 m CEP | UART | Supports raw output |
| [SIM28/SIM39](https://www.simcom.com/) | GPS | 2.5 m CEP | UART | SIMCom; integrated modules |
| [LOCOSYS LS2003X](https://www.locosys.com.tw/) | GPS, GLONASS | 2.5 m CEP | UART | LOCOSYS; 3-component solution |
| [MediaTek MT3339](https://www.mediatek.com/) | GPS | 2.5 m CEP | UART | MediaTek; used in many USB GPS dongles |

### Biometric & Physiological

| Sensor | Type | Output | Interface | Notes |
|--------|------|--------|-----------|-------|
| [MAX30102](https://www.analog.com/en/products/max30102.html) | Pulse oximeter (SpO₂) + heart rate | IR + Red photoplethysmography | I²C | Integrated LEDs; 18-bit ADC; finger/earlobe placement |
| [MAX30100](https://www.analog.com/en/products/max30100.html) | Pulse oximeter (SpO₂) + heart rate | IR + Red photoplethysmography | I²C | Older version of MAX30102; lower sample rate |
| [MAX30001](https://www.analog.com/en/products/max30001.html) | ECG + bioimpedance | Raw ECG waveform | SPI | 12-lead ECG capable; pacemaker detection |
| [MAX30003](https://www.analog.com/en/products/max30003.html) | Single-lead ECG | Raw ECG waveform | SPI | Lower cost; 1-lead ECG |
| [AD8232](https://www.analog.com/en/products/ad8232.html) | ECG/heart rate front-end | Analog output | Analog (requires ADC) | Single-lead ECG; instrumentation amplifier; built-in RLD |
| [ADS1299](https://www.ti.com/product/ADS1299) | 8-channel EEG/EMG | 24-bit ADC | SPI | TI; biomedical-grade; built-in programmable gain |
| [ADS131M08](https://www.ti.com/product/ADS131M08) | 8-channel 24-bit ADC | 24-bit | SPI | TI; low-power; standalone ECG/EEG |
| [OpenBCI Cyton](https://openbci.com/products/cyton-biosensing-board) | EEG/EMG/EKG | 8-channel 24-bit ADC | Radio (dongle) or BT | Open-source hardware and firmware; uses ADS1299 |
| [OpenBCI Ganglion](https://openbci.com/products/ganglion) | EEG/EMG/EKG | 4-channel 24-bit ADC | BLE, USB | OpenBCI; lower channel count; wireless |
| [OpenBCI CytonDaisy](https://openbci.com/products/cyton-daisy-biosensing-board) | EEG/EMG/EKG | 16-channel 24-bit ADC | Radio (dongle) or BT | Extended Cyton; 16 channels |
| [AS608](https://www.adafruit.com/product/751) | Optical fingerprint | Match score, template ID | UART | Grow-Inc; 160×160 pixel; FAR <0.001% |
| [R307](https://www.adafruit.com/product/751) | Optical fingerprint | Match score, template ID | UART | Higher resolution than AS608; 192×192 pixel |
| [R503](https://www.adafruit.com/product/4421) | Optical fingerprint | Match score, template ID | UART | Smaller; 160×160 pixel |
| [GT-511C3](https://www.sparkfun.com/products/14518) | Optical fingerprint | Match score, template ID | UART | ADH; 187×96 pixel |
| [MLX90640](https://www.melexis.com/en/product/MLX90640) | 32×24 IR thermal array | Temperature matrix (768 pixels) | I²C | Melexis; usable for fever screening with calibration |
| [MLX90641](https://www.melexis.com/en/product/MLX90641) | 16×12 IR thermal array | Temperature matrix (192 pixels) | I²C | Lower resolution than MLX90640; smaller package |
| [AMG8833](https://www.panasonic.com/global/business/industrial/devices/sensors/thermal-array.html) | 8×8 IR thermal array | Temperature matrix (64 pixels) | I²C | Panasonic; 10 Hz; used in human detection |
| [A矽睿 QMA8981](http://www.xmxc.cn/) | Accelerometer for fall detection | 3-axis | I²C | Used in wearable fall detection |

### Soil & Water Moisture

| Sensor | Type | Range | Interface | Notes |
|--------|------|-------|-----------|-------|
| [SEN0193 (DFRobot Capacitive)](https://www.dfrobot.com/product-1380.html) | Capacitive soil moisture | 0–3000 ADC units | Analog | Corrosion-resistant; coated surface |
| [YL-69 / HL-69](https://www.aliexpress.com/w/wholesale-yl-69-soil-moisture.html) | Resistive soil moisture | 0–1023 ADC | Analog | Low cost; corrosion-prone electrodes |
| [v1.2 Capacitive Soil Moisture](https://github.com/RoboticsBrno/Capacitive_Soil_Moisture_Sensor) | Capacitive soil moisture | 0–VDD | Analog | Open-source design; 555 timer-based frequency output |
| [TEROS 10](https://www.metergroup.com/products/teros-10/) | Volumetric water content | 0–100% VWC | Analog (SDI-12 option) | Research-grade; ±3% accuracy |
| [SM300](https://www.delta-t.co.uk/product/sm300/) | Soil moisture | 0–100% VWC | Analog (0–1V) | Delta-T; ±2.5% accuracy |
| [Hydros 21](https://www.metergroup.com/products/hydros-21/) | Soil moisture + EC + temperature | 0–700 MPa | SDI-12 | Meter Group; matric potential + EC |
| [Capacitive Soil Moisture v2.0](https://github.com/) | Capacitive soil moisture | 0–VDD | Analog | LM555-based frequency output; open-source |

### Sound & Acoustic

| Sensor | Type | Range | Interface | Notes |
|--------|------|-------|-----------|-------|
| [INMP441](https://www.invensense.com/products/inmp441/) | MEMS microphone (omnidirectional) | −26 dB sensitivity | I²S | 24-bit; 65 dBA SNR; bottom port |
| [ICS43434](https://www.tdk.com/ics43434/) | MEMS microphone (omnidirectional) | −26 dB sensitivity | I²S | 24-bit; 65 dBA SNR; TDK InvenSense |
| [MP34DT01](https://www.st.com/en/mems-and-sensors/mp34dt01.html) | MEMS microphone (omnidirectional) | −26 dB sensitivity | PDM | ST; 63 dB SNR; top port |
| [SPH0645LM4H](https://www.diodes.com/product/SPH0645LM4H) | MEMS microphone | −26 dB sensitivity | I²S | Diodes Inc; bottom port |
| [MAX9814](https://www.analog.com/en/products/max9814.html) | Electret microphone amplifier | 40–60 dB gain | Analog (AGC) | Maxim; auto gain control; 20–20 kHz |
| [KY-037 / KY-038](https://www.aliexpress.com/w/wholesale-ky-037-sound-sensor.html) | Sound level detector | Threshold detection | Digital + Analog | LM393 comparator; adjustable threshold |
| [MSBG2718](https://www.mouser.com/ProductDetail/MSBG2718) | Sound level meter module | 30–130 dBA | UART | IEC 61672-2 Class 2; A-weighting |
| [Adafruit I2S MEMS Microphone (ICS43434)](https://www.adafruit.com/product/6049) | MEMS microphone breakout | −26 dB | I²S | Adafruit breakout; 3.3V |
| [Adafruit Electret Microphone Amplifier (MAX4466)](https://www.adafruit.com/product/1063) | Electret mic + amplifier | 20–20 kHz | Analog | Adjustable gain; 2.4–5V |
| [Seeed Grove Sound Sensor](https://www.seeedstudio.com/Grove-Sound-Sensor.html) | Sound intensity detection | Threshold | Analog | LM358 op-amp; Grove connector |
| [PDM Microphone Library](https://github.com/philScholl/arduino-pdm-decimation) | PDM-to-PCM conversion | — | PDM | Arduino library for PDM MEMS mics |

### Force, Weight & Torque

| Sensor | Type | Range | Interface | Notes |
|--------|------|-------|-----------|-------|
| [HX711](https://www.digikey.com/en/products/detail/hx711) | 24-bit load cell ADC | ±40 mV | Digital (clock+data) | 2-channel; PGA; 10/80 SPS |
| [NAU7802](https://www.nuvoton.com/products/iot-consumer-ics/sensor-condition-ics/load-cell/) | 24-bit load cell ADC | ±20 mV | I²C | Nuvoton; Qwiic-compatible |
| [Single-point load cell](https://www.sparkfun.com/products/10245) | Strain gauge load cell | 1–50 kg | Analog (Wheatstone bridge) | Requires HX711 or NAU7802 |
| [S-type load cell](https://www.sparkfun.com/products/14331) | Tension/compression load cell | 1–100 kg | Analog (Wheatstone bridge) | S-shaped; 1 mV/V output |
| [FSR402](https://www.interlinkelectronics.com/fsr-402) | Force-sensing resistor | 0–10 kg | Analog (resistance) | Interlink Electronics; 0.5" sensing area |
| [FSR406](https://www.interlinkelectronics.com/fsr-406) | Force-sensing resistor | 0–50 kg | Analog (resistance) | Interlink Electronics; 1.5" sensing area |
| [FlexiForce A201](https://www.tekscan.com/products/flex/force-sensors) | Thin-film force sensor | 0–25 lbs (various) | Analog (resistance) | Tekscan; 0.205" sensing area |
| [Load Cell Combiner (SparkFun)](https://www.sparkfun.com/products/13253) | HX711 + load cell interface | — | Digital (clock+data) | SparkFun; combines 4 load cells |
| [TAL220](https://www.digikey.com/en/products/detail/tal220) | Miniature load cell | 0–5 kg | Analog (Wheatstone bridge) | Low-profile; 1 mV/V |

### Radiation & UV

| Sensor | Type | Range | Interface | Notes |
|--------|------|-------|-----------|-------|
| [Si1145](https://www.silabs.com/sensors/optical/si1145) | UV index + visible + IR | UV index 0–11+ | I²C | Silicon Labs; 3-channel |
| [VEML6075](https://www.vishay.com/docs/84304/veml6075.pdf) | UVA + UVB sensor | UVA/UVB mW/cm² | I²C | Vishay; 16-bit; calculates UV index |
| [ML8511](https://www.sparkfun.com/products/12823) | UV intensity | 0–15 mW/cm² | Analog (voltage) | SparkFun breakout; 3.3–5V |
| [GUVA-S12SD](https://www.guvansensor.com/) | UVA sensor | 0–500 mW/cm² | Analog (current) | UV photodiode; requires transimpedance amp |
| [Geiger counter (J305γ tube)](https://www.aliexpress.com/w/wholesale-geiger-counter-module.html) | Ionizing radiation (gamma, beta) | 0–100 mR/h | Digital (pulse count) | J305γ GM tube; pulse output |
| [RadiationD v1.1 (CAJOE)](https://www.aliexpress.com/w/wholesale-radiation-sensor-arduino.html) | Ionizing radiation | Pulse counting | Digital | Connects to GM tube; pulse counter |
| [TSL2561](https://ams.com/tsl2561) | Ambient light (visible + IR) | 0.1–40000 lx | I²C | Dual-channel; 16-bit |

### pH, Conductivity & Water Quality

| Sensor | Type | Range | Interface | Notes |
|--------|------|-------|-----------|-------|
| [DFRobot Analog pH Sensor](https://www.dfrobot.com/product-1025.html) | pH electrode amplifier | pH 0–14 | Analog (0–3.5V) | BNC connector; ±0.1 pH accuracy |
| [DFRobot Gravity: Analog EC Sensor](https://www.dfrobot.com/product-1694.html) | Conductivity sensor | 0–20 mS/cm | Analog | K=1 probe; 0–3.3V output |
| [Industrial pH electrode (E201)](https://www.aliexpress.com/w/wholesale-ph-electrode-e201.html) | Glass pH electrode | pH 0–14 | Analog (mV, requires amplifier) | BNC connector; ±0.01 pH |
| [Conductivity probe (DJS-1)](https://www.aliexpress.com/w/wholesale-conductivity-probe.html) | Platinum conductivity sensor | 0–20 mS/cm | Analog (resistance) | K=1 electrode; for water quality |
| [Atlas Scientific EZO pH](https://atlas-scientific.com/ph/) | pH sensor module | pH 0–14 | UART, I²C, analog | Isolated; ±0.002 accuracy |
| [Atlas Scientific EZO EC](https://atlas-scientific.com/ec/) | Conductivity sensor module | 0–200 mS/cm | UART, I²C, analog | Isolated; 5 ranges |
| [Atlas Scientific EZO DO](https://atlas-scientific.com/do/) | Dissolved oxygen sensor | 0–50 mg/L | UART, I²C, analog | Isolated; optical sensing |
| [Gravity: DS18B20 Waterproof (for water temp)](https://www.dfrobot.com/product-1025.html) | Waterproof temperature | −55°C to +125°C | OneWire | Stainless steel probe |

### Encoder & Position

| Sensor | Type | Range | Interface | Notes |
|--------|------|-------|-----------|-------|
| [EC11 Rotary Encoder](https://www.aliexpress.com/w/wholesale-ec11-rotary-encoder.html) | Incremental rotary encoder | 360° (continuous) | Digital (quadrature) | 20 PPR; with pushbutton |
| [AS5600](https://ams.com/as5600) | Magnetic rotary encoder | 0–360° | I²C, PWM, analog | 12-bit (4096 positions); magnet-based |
| [AS5048A](https://ams.com/as5048a) | Magnetic rotary encoder | 0–360° | SPI, PWM | 14-bit (16384 positions) |
| [AS5047P](https://ams.com/as5047p) | Magnetic rotary encoder | 0–360° | SPI, ABI | 14-bit; automotive-grade |
| [MT6701](https://www.magnetek.com.tw/) | Magnetic rotary encoder | 0–360° | I²C, SPI, ABI | 14-bit; MagnTek |
| [HEDS-5540](https://www.broadcom.com/products/optical-encoders/encoder-modules/heds-5540) | Optical rotary encoder | 360° | Quadrature | Broadcom; 512/1024 PPR |
| [Linear potentiometer](https://www.aliexpress.com/w/wholesale-linear-potentiometer-sensor.html) | Linear position | 0–100 mm (various) | Analog (voltage divider) | Slider-type; 10 kΩ |
| [VL53L0X (as linear position)](https://www.st.com/en/imaging-and-photonics-solutions/vl53l0x.html) | Time-of-Flight linear | 30–2000 mm | I²C | ST; non-contact linear position |

### Vibration & Acceleration (Dedicated)

| Sensor | Type | Range | Interface | Notes |
|--------|------|-------|-----------|-------|
| [ADXL335](https://www.analog.com/en/products/adxl335.html) | 3-axis accelerometer (analog) | ±3 g | Analog (300 mV/g) | Analog Devices; low-power; 3-axis |
| [ADXL377](https://www.analog.com/en/products/adxl377.html) | 3-axis accelerometer (analog) | ±200 g | Analog (650 mV/g) | High-g; shock/vibration |
| [MMA7361](https://www.nxp.com/products/sensors/motion-sensors/accelerometers/mma7361l) | 3-axis accelerometer (analog) | ±1.5 g / ±6 g | Analog (800 mV/g) | NXP; selectable range; low-power |
| [SW-420](https://www.aliexpress.com/w/wholesale-sw-420-vibration-sensor.html) | Vibration switch | Threshold | Digital | LM393 comparator; adjustable sensitivity |
| [Piezo vibration sensor](https://www.sparkfun.com/products/10293) | Piezoelectric vibration | mV output | Analog (requires amplifier) | SparkFun; disc piezo |
| [ADXL1002](https://www.analog.com/en/products/adxl1002.html) | Single-axis accelerometer (high bandwidth) | ±50 g | Analog (100 mV/g) | ADI; 11 kHz bandwidth; low noise (25 μg/√Hz) |
| [IEPE/ICP accelerometer](https://www.pcb.com/) | Industrial vibration sensor | ±5 g to ±1000 g | IEPE (constant current) | PCB Piezotronics; 4–20 mA or IEPE output |
| [ADMP401](https://www.analog.com/en/products/admp401.html) | Omnidirectional MEMS microphone | −42 dBV/Pa | Analog | ADI; MEMS; 100 Hz to 15 kHz |

---

## Sensor Fusion & Filtering

| Algorithm / Library | Description | Language | Repository |
|---------------------|-------------|----------|------------|
| [Kalman Filter](https://en.wikipedia.org/wiki/Kalman_filter) | Optimal recursive filter for linear systems with Gaussian noise | — | Mathematical framework; many implementations |
| [Extended Kalman Filter (EKF)](https://en.wikipedia.org/wiki/Extended_Kalman_filter) | Kalman filter linearized for non-linear systems | — | Used in `robot_localization` ROS package |
| [Madgwick Filter](https://x-io.co.uk/open-source-imu-and-ahrs-algorithms/) | Gradient-descent IMU sensor fusion (gyro + accel + mag → quaternion) | C, MATLAB | [github.com/arduino-libraries/MadgwickAHRS](https://github.com/arduino-libraries/MadgwickAHRS) |
| [Mahony Filter](https://x-io.co.uk/open-source-imu-and-ahrs-algorithms/) | Complementary filter-based IMU fusion | C | Same repository as Madgwick |
| [Complementary Filter](https://en.wikipedia.org/wiki/Complementary_filter) | Weighted combination of high-pass (gyro) and low-pass (accel) | C, Python | Simple; low computational overhead |
| [RTIMULib](https://github.com/RPi-Distro/RTIMULib) | C++/Python 9-DoF sensor fusion (Kalman, EKF, DCM) | C++, Python | [github.com/RPi-Distro/RTIMULib](https://github.com/RPi-Distro/RTIMULib) |
| [SensorFusion (ARM)](https://github.com/ARMmbed/sensor-fusion) | Mbed OS sensor fusion library | C++ | [github.com/ARMmbed/sensor-fusion](https://github.com/ARMmbed/sensor-fusion) |
| [arduinoFFT](https://github.com/kosme/arduinoFFT) | Fast Fourier Transform for Arduino | C++ | [github.com/kosme/arduinoFFT](https://github.com/kosme/arduinoFFT) |
| [RunningAverage](https://github.com/RobTillaart/RunningAverage) | Running average and running median for smoothing | C++ | [github.com/RobTillaart/RunningAverage](https://github.com/RobTillaart/RunningAverage) |
| [KalmanFilter (TKJElectronics)](https://github.com/TKJElectronics/KalmanFilter) | Kalman filter for IMU gyro + accel angle estimation | C++ | [github.com/TKJElectronics/KalmanFilter](https://github.com/TKJElectronics/KalmanFilter) |
| [scipy.signal](https://docs.scipy.org/doc/scipy/reference/signal.html) | Signal processing: filters, FFT, spectral analysis | Python | Part of SciPy |
| [statsmodels](https://www.statsmodels.org/) | Statistical models, time-series analysis | Python | For sensor data analysis |

---

## Signal Conditioning & ADC

| Component | Type | Resolution | Interface | Notes |
|-----------|------|------------|-----------|-------|
| [ADS1115](https://www.ti.com/product/ADS1115) | 4-channel ADC | 16-bit | I²C | TI; programmable gain amplifier; ±256 mV to ±6.144 V ranges |
| [ADS1015](https://www.ti.com/product/ADS1015) | 4-channel ADC | 12-bit | I²C | TI; 3.3 kSPS sample rate |
| [MCP3008](https://www.microchip.com/en-us/product/MCP3008) | 8-channel ADC | 10-bit | SPI | Microchip; used with Raspberry Pi for analog sensors |
| [MCP3208](https://www.microchip.com/en-us/product/MCP3208) | 8-channel ADC | 12-bit | SPI | Microchip; same pinout as MCP3008 |
| [HX711](https://www.digikey.com/en/products/detail/hx711) | 24-bit load cell ADC | 24-bit | Digital (clock+data) | For strain gauge/weight sensors; built-in PGA |
| [INA219](https://www.ti.com/product/INA219) | Current shunt + bus voltage monitor | 12-bit | I²C | Measures current through shunt resistor |
| [XTR115/XTR116](https://www.ti.com/product/XTR115) | 4–20 mA current loop transmitter | — | Analog | TI; converts voltage to industrial 4–20 mA signal |
| [AD620](https://www.analog.com/en/products/ad620.html) | Instrumentation amplifier | — | Analog | Low-noise; for bridge sensor amplification (load cells, strain gauges) |
| [AD8421](https://www.analog.com/en/products/ad820.html) | Instrumentation amplifier | — | Analog | ADI; low noise; high CMRR for sensor signal conditioning |
| [OP07](https://www.analog.com/en/products/op07.html) | Precision operational amplifier | — | Analog | Low offset voltage; for sensor amplification circuits |
| [Voltage divider](https://en.wikipedia.org/wiki/Voltage_divider) | Passive analog circuit | — | — | Scales sensor output voltage to ADC input range |
| [Low-pass RC filter](https://en.wikipedia.org/wiki/Low-pass_filter) | Passive analog filter | — | — | Removes high-frequency noise from sensor signals |

---

## Data Logging & Sensor Data Collection

| Tool | Type | Platform | Notes |
|------|------|----------|-------|
| [Adafruit SD Card Breakout](https://www.adafruit.com/product/254) | Stand-alone data logger | Embedded | Logs sensor data to microSD without host PC |
| [OpenLog](https://github.com/nseidle/OpenLog) | Serial data logger | Embedded | SparkFun; logs UART data to microSD card |
| [OpenLog Artemis](https://github.com/sparkfun/OpenLog_Artemis) | Sensor data logger | Embedded | SparkFun; onboard sensors; microSD logging |
| [InfluxDB Telegraf](https://www.influxdata.com/time-series-platform/telegraf/) | Metrics collector | Cross-platform | 200+ input plugins; collects sensor data from various sources |
| [sensorLogger](https://github.com/ChristianKuehnel/sensorLogger) | Arduino sensor logger | Arduino | Logs sensor data to SD card with timestamps |
| [SdFat](https://github.com/greiman/SdFat) | SD card library | Arduino | Fast FAT/exFAT library for sensor data logging |
| [Low-Power Logger](https://github.com/rocketscream/Low-Power) | Power-optimized logging | Arduino | Minimal power consumption for long-term sensor logging |
| [EnviroDIY Mayfly](https://github.com/EnviroDIY/Mayfly-Data-Logger) | Environmental data logger | Arduino-based | Open-source environmental sensor logger platform |
| [SODAQ SFF](https://github.com/SODAQcom) | Solar-powered sensor logger | Embedded | Open-source; solar-powered environmental monitoring |

---

## Industrial & Automotive Sensors

### Industrial Automation

| Sensor | Type | Interface | Notes |
|--------|------|-----------|-------|
| [Industrial RTD (PT100/PT1000)](https://en.wikipedia.org/wiki/Resistance_thermometer) | Temperature (2/3/4-wire) | Analog, Modbus | IEC 60751 accuracy classes; 100 Ω (PT100) or 1000 Ω (PT1000) at 0°C |
| [Thermocouple (K/J/T/E/N/R/S/B)](https://en.wikipedia.org/wiki/Thermocouple) | Temperature | Analog, cold-junction compensation | IEC 60584; K-type most common (−200°C to +1300°C) |
| [4–20 mA current loop](https://en.wikipedia.org/wiki/Current_loop) | Analog signal transmission | Current | 4 mA = zero, 20 mA = full scale; self-powered |
| [0–10 V signal](https://en.wikipedia.org/wiki/Voltage_signals) | Analog signal | Voltage | Legacy industrial; requires separate power supply |
| [Industrial pressure transducer](https://www.tek.com/en/pressure-transducers) | Pressure | 4–20 mA, 0–10 V, Modbus | IP65/IP67 rated; ceramic/stainless steel |
| [Industrial load cell](https://www.hbm.com/) | Weight/force | 4–20 mA, Modbus, CAN | Hermetically sealed; OIML certified |
| [Proximity sensor (inductive)](https://www.sick.com/) | Metal detection | NPN/PNP, 4–20 mA | Non-contact; sensing distance 1–50 mm |
| [Proximity sensor (capacitive)](https://www.sick.com/) | Material detection | NPN/PNP, 4–20 mA | Detects non-metallic materials; 1–30 mm |
| [Photoelectric sensor](https://www.bannerengineering.com/) | Object detection | NPN/PNP, relay | Through-beam, retroreflective, diffuse |
| [Encoder (rotary)](https://www.heidenhain.com/) | Angle/position | Incremental, absolute (SSI, BiSS, SPI) | Optical or magnetic; 1–65536 PPR |
| [Industrial ultrasonic sensor](https://www.sick.com/) | Distance/fluid level | 4–20 mA, 0–10 V, switching | IP67 rated; 50 mm to 10 m range |
| [Vibration sensor (industrial)](https://www.meggitt.com/) | Vibration/condition monitoring | 4–20 mA, IEPE | Accelerometer with integrated electronics |
| [Leak detection](https://www.detcon.com/) | Fluid/gas leak | Switching, 4–20 mA | Cable or point sensors |
| [Flow meter (electromagnetic)](https://www.emerson.com/) | Fluid flow | 4–20 mA, Modbus | Faraday's law; requires conductive fluid |
| [Flow meter (ultrasonic)](https://www.sick.com/) | Fluid flow | 4–20 mA, Modbus | Clamp-on or inline; no pressure drop |

### Automotive (OBD-II / CAN)

| Sensor | Interface | Notes |
|--------|-----------|-------|
| [OBD-II PID](https://en.wikipedia.org/wiki/OBD-II_PIDs) | CAN bus (ISO 15765-4) | Parameter IDs for vehicle data; Mode $01 (real-time), $02 (freeze frame) |
| [ELM327](https://www.elmelectronics.com/) | OBD-II adapter | AT command interface; USB/Bluetooth |
| [STN1110](https://www.elmelectronics.com/) | OBD-II adapter | — | — | ELM Electronics; OBD-II to serial |
| [OBD tester software](https://www.whichcar.com.au/what-car/obd-software) | PC software | Torque Pro (Android), ScanTool.net (PC) |
| [CAN bus (ISO 11898)](https://en.wikipedia.org/wiki/CAN_bus) | Differential serial | 500 kbps typical; 11-bit or 29-bit identifiers |
| [SAE J1939](https://en.wikipedia.org/wiki/J1939) | CAN bus | 250 kbps |
| [OBD-II via ELM327](https://github.com/) | Python libraries | `python-OBD`, `obd` (Ruby) |

### Modbus Sensors

| Sensor | Type | Interface | Notes |
|--------|------|-----------|-------|
| [Temperature/humidity](https://www.delta.org/) | Environmental | Modbus RTU (RS-485) | Industrial; 0–100% RH, −40°C to +80°C |
| [Pressure transducer](https://www.ysfine.com/) | Pressure | Modbus RTU (RS-485) | 0–400 bar; 0.25% accuracy |
| [Energy meter](https://www.acuvim.com/) | Power/energy | Modbus RTU/TCP | 0–600 V, 0–1000 A; 0.5% accuracy |
| [Level sensor](https://www.ott.com/) | Fluid level | Modbus RTU | Ultrasonic; 0–10 m |
| [pH sensor](https://www.hach.com/) | pH | Modbus RTU | Industrial; 0–14 pH |
| [Conductivity sensor](https://www.hach.com/) | Conductivity | Modbus RTU | 0–500 mS/cm |

---

## Sensor Firmware & Embedded Platforms

| Platform | Type | Notes |
|----------|------|-------|
| [ESPHome](https://esphome.io/) | ESP firmware framework | YAML configuration; compiles to ESP-IDF/Arduino; 300+ sensor components |
| [Tasmota](https://tasmota.github.io/) | ESP firmware | Pre-compiled; web UI; sensor drivers for BME280, SHT3x, DS18B20, etc. |
| [ESPEasy](https://www.letscontrolit.com/) | ESP firmware | Web interface; plugin-based sensor support; MQTT/HTTP output |
| [MicroPython sensor drivers](https://github.com/micropython/micropython) | Python for microcontrollers | Built-in I²C, SPI, ADC classes; community sensor drivers |
| [CircuitPython sensor bundle](https://github.com/adafruit/Adafruit_CircuitPython_Bundle) | Python for microcontrollers | 300+ Adafruit sensor drivers; plug-and-play on supported boards |
| [Zephyr sensor subsystem](https://docs.zephyrproject.org/latest/hardware/peripherals/sensor.html) | RTOS sensor framework | Unified sensor API; drivers for 100+ sensors |
| [MySensors](https://www.mysensors.org/) | Wireless sensor network framework | NRF24L01/RFM69 radio; Arduino-compatible; gateway to MQTT |
| [The Things Network / LoRaWAN](https://www.thethingsnetwork.org/) | LoRaWAN sensor network | Long-range sensor data; TTN MQTT integration; open LoRaWAN stack |
| [LoRaMac-node](https://github.com/Lora-net/LoRaMac-node) | LoRaWAN stack | Semtech reference implementation; sensor node firmware |
| [RuuviTag firmware](https://github.com/ruuvi/ruuvi.firmware) | BLE environmental sensor | Open-source; BME280, accelerometer, nRF52-based |
| [OpenSensorFirmware](https://github.com/OpenSensorFirmware) | Multi-sensor firmware | Unified framework for environmental sensor nodes |
| [SensorFusion (ARM Mbed)](https://github.com/ARMmbed/sensor-fusion) | Mbed OS sensor fusion | C++; 9-DoF IMU fusion for Mbed platforms |

---

## Simulation & Virtual Hardware

| Tool | Type | Platform | Notes |
|------|------|----------|-------|
| [Wokwi](https://wokwi.com/) | Online simulator | Web browser | Simulates Arduino, ESP32, STM32, Raspberry Pi Pico; virtual sensors (DHT22, ultrasonic, keypad, etc.) |
| [Tinkercad Circuits](https://www.tinkercad.com/circuits) | Online circuit simulator | Web browser | Autodesk; Arduino Uno with virtual sensors; block-based and text code |
| [SimulIDE](https://simulide.blogspot.com/) | Desktop circuit simulator | Cross-platform | Open-source; simulates Arduino, PIC, AVR; includes sensor components |
| [Proteus](https://www.labcenter.com/) | Circuit simulation | Windows | Commercial; microcontroller simulation with sensor models; PCB design |
| [Renode](https://renode.io/) | IoT system simulator | Cross-platform | Antmicro; simulates full IoT systems including sensor peripherals; used for CI testing |
| [QEMU](https://www.qemu.org/) | Machine emulator | Cross-platform | Can simulate ARM/MIPS/RISC-V boards; limited sensor peripheral simulation |
| [Virtual Breadboard](https://www.virtualbreadboard.com/) | Breadboard simulator | Windows | Visual microcontroller and sensor simulation |
| [PySim](https://github.com/pysim) | Sensor simulation library | Python | Various community implementations for virtual sensor testing |
| [MATLAB/Simulink](https://www.mathworks.com/products/simulink.html) | Model-based design | Cross-platform | Commercial; sensor modeling, signal processing, hardware-in-the-loop |
| [Fritzing](https://fritzing.org/) | Breadboard view + PCB design | Cross-platform | Not a simulator; visual wiring reference for sensor connections |

---

## Sensor Hardware Platforms & Breakout Boards

### Sensor Breakout Boards (I²C/SPI)

| Board | Sensor | Interface | Manufacturer | Notes |
|-------|--------|-----------|-------------|-------|
| [Adafruit BME280](https://www.adafruit.com/product/2652) | BME280 | I²C, SPI | Adafruit | 3.3V logic; voltage regulator; level shifters |
| [Adafruit BME680](https://www.adafruit.com/product/3660) | BME680 | I²C, SPI | Adafruit | Environmental (temp, humidity, pressure, gas) |
| [Adafruit SHT31-D](https://www.adafruit.com/product/2857) | SHT31-D | I²C | Adafruit | ±2% RH; 3-5V compatible |
| [Adafruit CCS811](https://www.adafruit.com/product/3566) | CCS811 | I²C | Adafruit | TVOC/eCO₂; interrupt pin |
| [Adafruit SGP40](https://www.adafruit.com/product/4876) | SGP40 | I²C | Adafruit | VOC index; STEMMA QT connector |
| [Adafruit INA219](https://www.adafruit.com/product/904) | INA219 | I²C | Adafruit | Current/voltage/power; 3.3-5V compatible |
| [Adafruit MLX90614](https://www.adafruit.com/product/1748) | MLX90614 | I²C | Adafruit | Non-contact IR temperature; 3.3V |
| [Adafruit APDS9960](https://www.adafruit.com/product/3595) | APDS9960 | I²C | Adafruit | Gesture, proximity, ambient light, color |
| [Adafruit AS7341](https://www.adafruit.com/product/4699) | AS7341 | I²C | Adafruit | 11-channel visible light spectrum |
| [Adafruit VCNL4040](https://www.adafruit.com/product/4661) | VCNL4040 | I²C | Adafruit | Proximity + ambient light |
| [Adafruit MAX31855](https://www.adafruit.com/product/269) | MAX31855 | SPI | Adafruit | K-type thermocouple amplifier |
| [Adafruit MAX31865](https://www.adafruit.com/product/3328) | MAX31865 | SPI | Adafruit | PT100/PT1000 RTD amplifier |
| [SparkFun Qwiic BME280](https://www.sparkfun.com/products/14348) | BME280 | I²C | SparkFun | Qwiic connector; 3.3V |
| [SparkFun Qwiic SCD4x](https://www.sparkfun.com/products/18337) | SCD41 | I²C | SparkFun | NDIR CO₂; Qwiic connector |
| [SparkFun Qwiic MLX90640](https://www.sparkfun.com/products/14847) | MLX90640 | I²C | SparkFun | 32x24 thermal camera; Qwiic |
| [SparkFun Qwiic GPS (ZOE-M8Q)](https://www.sparkfun.com/products/15136) | ZOE-M8Q | I²C, UART | SparkFun | Concurrent GNSS; Qwiic; patch antenna |
| [SparkFun Qwiic Scale (NAU7802)](https://www.sparkfun.com/products/15242) | NAU7802 | I²C | SparkFun | 24-bit load cell ADC; Qwiic |
| [Seeed Grove BME280](https://www.seeedstudio.com/Grove-Barometer-HighAccuracy-Sensor-BME280.html) | BME280 | I²C | Seeed | Grove connector; 3.3-5V |
| [Seeed Grove SCD40](https://www.seeedstudio.com/Grove-SCD40-CO2-Temperature-Humidity-Sensor-SCD400.html) | SCD40 | I²C | Seeed | NDIR CO₂; Grove connector |
| [Seeed Grove IMU 9DOF (ICM20600 + AK09918)](https://www.seeedstudio.com/Grove-IMU-9DOF-v2-0.html) | ICM20600 + AK09918 | I²C, SPI | Seeed | 9-DoF IMU; Grove connector |
| [Seeed Grove PM2.5 (PMSA003I)](https://www.seeedstudio.com/Grove-Laser-PM2-5-Sensor-PMSA003I.html) | PMSA003I | I²C, UART | Seeed | Particulate matter; Grove connector |
| [DFRobot Gravity: BME280](https://www.dfrobot.com/product-1846.html) | BME280 | I²C | DFRobot | Gravity connector; 3.3-5V |
| [DFRobot Gravity: SHT31](https://www.dfrobot.com/product-1783.html) | SHT31 | I²C | DFRobot | ±2% RH; Gravity connector |
| [DFRobot Gravity: SEN0193 Capacitive Soil Moisture](https://www.dfrobot.com/product-1380.html) | Capacitive soil moisture | Analog | DFRobot | Corrosion-resistant; Gravity connector |
| [Pololu VL53L1X](https://www.pololu.com/product/3415) | VL53L1X | I²C | Pololu | Time-of-Flight; 4m range; 3.3V |
| [Pololu LSM6DSO](https://www.pololu.com/product/3455) | LSM6DSO | I²C, SPI | Pololu | 6-DoF IMU; 3.3V; compact |
| [Pimoroni BME680 Breakout](https://shop.pimoroni.com/products/bme680-breakout) | BME680 | I²C, SPI | Pimoroni | Environmental; pHAT/SHIM compatible |
| [Pimoroni LTR-559](https://shop.pimoroni.com/products/ltr-559-light-proximity-sensor-breakout) | LTR-559 | I²C | Pimoroni | Ambient light + proximity |

### Multi-Sensor Boards

| Board | Sensors | Interface | Platform | Notes |
|-------|---------|-----------|----------|-------|
| [Adafruit Sense HAT (RPi)](https://www.adafruit.com/product/3261) | BME280, LSM9DS1, HTS221, LPS25H, TCS3472, APDS9960 | I²C | Raspberry Pi | 6 sensors on one HAT |
| [Pimoroni Enviro+](https://shop.pimoroni.com/products/enviro-plus) | BME280, LTR-559, MICS6814, MSM4210, PMS5003 | I²C, UART, ADC | Raspberry Pi | Environmental + particulate matter |
| [Pimoroni Breakout Garden](https://shop.pimoroni.com/products/breakout-garden) | Various I²C breakouts | I²C | Raspberry Pi | Stackable sensor board system |
| [Seeed Wio Terminal](https://www.seeedstudio.com/Wio-Terminal-p-4509.html) | Light, microphone, accelerometer, IR | Analog, I²C, PDM | ATSAMD51 | Built-in sensors; expansion slots |
| [M5Stack AtomS3](https://shop.m5stack.com/products/atoms3-esp32s3-dev-kit) | IR temperature, accelerometer | I²C | ESP32-S3 | Compact sensor node |
| [M5Stack ENV III Unit](https://shop.m5stack.com/products/env-iii-unit) | BME280, SHT30, BMP280 | I²C | M5Stack/Qwiic | Environmental sensor module |
| [M5Stack Air Quality Unit](https://shop.m5stack.com/products/air-quality-unit-sgp30) | SGP30 | I²C | M5Stack/Qwiic | TVOC/eCO₂ |
| [RuuviTag](https://ruuvi.com/) | BME280, LIS2DH12, nRF52 temp | I²C | nRF52832 | BLE beacon; open-source firmware |
| [SensorTag CC2650](https://www.ti.com/tool/CC2650STK) | TMP007, OPT3001, HDC1000, BMP280, MPU9250 | I²C | CC2650 | TI reference design; BLE |
| [micro:bit sensor boards](https://microbit.org/accessories/) | Various | Edge connector | BBC micro:bit | Multiple sensor add-ons |

### Sensor Interface Boards

| Board | Purpose | Interface | Notes |
|-------|---------|-----------|-------|
| [Adafruit STEMMA QT boards](https://www.adafruit.com/category/1076) | I²C sensor connectivity | I²C (JST-SH) | Plug-and-play I²C sensors; 3.3V |
| [SparkFun Qwiic boards](https://www.sparkfun.com/qwiic.html) | I²C sensor connectivity | I²C (JST-SH) | Standardized I²C connector |
| [Seeed Grove boards](https://www.seeedstudio.com/category/111.html) | Sensor connectivity | Analog, I²C, UART, SPI | 4-pin connector standard |
| [DFRobot Gravity boards](https://www.dfrobot.com/category-145.html) | Sensor connectivity | Analog, I²C, UART | 3-pin connector; 3.3-5V compatible |
| [mikroBUS boards](https://www.mikroe.com/mikrobus) | Sensor/ peripheral connectivity | SPI, I²C, UART, analog, PWM | MikroElektronika; 1600+ click boards |
| [Adafruit FeatherWing sensor boards](https://www.adafruit.com/category/1073) | Sensor add-ons for Feather | I²C, SPI, analog | Stack on Feather boards |
| [Raspberry Pi Sense HAT](https://www.raspberrypi.com/products/sense-hat/) | Multi-sensor HAT | I²C | IMU, pressure, humidity, temperature, joystick |
| [Raspberry Pi AI Camera](https://www.raspberrypi.com/products/ai-camera/) | Camera + ML | CSI | Sony IMX500 with on-sensor AI |

---

## Sensor-Specific Tools

| Tool | Purpose | Notes |
|------|---------|-------|
| [BSEC (Bosch Software Environmental Cluster)](https://www.bosch-sensortec.com/software-tools/software/bsec/) | BME680/BME688 IAQ processing | Converts raw gas resistance to IAQ, CO₂-eq, VOC-eq |
| [BSEC 2.0](https://www.bosch-sensortec.com/software-tools/software/bsec/) | BME688 AI gas identification | Machine-learning-based gas classification |
| [Sensirion Sensor Bridge](https://www.sensirion.com/en/environmental-sensors/software/) | Sensirion sensor configuration | I²C configuration and data readout |
| [STSW-IMP001 (LSM6DSO)](https://www.st.com/en/embedded-software/stsw-imp001.html) | LSM6DSO configuration | STMicroelectronics; IMU setup |
| [u-center (u-blox)](https://www.u-blox.com/en/product/u-center) | GNSS module configuration | Windows tool for u-blox GPS modules |
| [RTCM (Real-Time Correction Message)](https://www.rtcm.org/) | GNSS RTK correction data | Standard for differential GPS corrections |
| [SensorCal](https://github.com/) | Multi-sensor calibration | Community tools for IMU, temperature, humidity calibration |
| [imu-tools](https://github.com/ccny-ros-pkg/imu_tools) | IMU filtering and visualization | ROS; Madgwick/Mahony fusion; RViz display |
| [OpenLog Artemis](https://github.com/sparkfun/OpenLog_Artemis) | Sensor data logger | SparkFun; SAMD21-based; SD card logging |
| [EnviroDIY Sensor Library](https://github.com/EnviroDIY/EnviroDIY_Sensors) | Environmental sensor drivers | Arduino library for Mayfly data logger |
| [SDI-12 Library](https://github.com/EnviroDIY/SDI-12) | SDI-12 protocol | Arduino library for SDI-12 sensors |
| [Sensor Data Logger (Raspberry Pi)](https://github.com/kevinjsullivan/RPi-Sensor-Logger) | RPi sensor data collection | Python; multiple sensor support; CSV output |

---

## Calibration

| Tool / Method | Purpose | Notes |
|---------------|---------|-------|
| [Reference thermometer](https://en.wikipedia.org/wiki/Thermometer#Calibration) | Temperature sensor calibration | Ice bath (0°C) and boiling water (100°C at sea level) method |
| [Reference hygrometer](https://www.sensirion.com/en/about-sensirion/news-media/blog/how-to-calibrate-humidity-sensors/) | Humidity sensor calibration | Salt solution method (75% RH at 25°C with NaCl saturated solution) |
| [Kalibr](https://github.com/ethz-asl/kalibr) | Camera + IMU calibration | ETH Zurich; multiple camera and IMU intrinsic/extrinsic calibration |
| [ROS camera_calibration](http://wiki.ros.org/camera_calibration) | Camera intrinsic calibration | ROS package; checkerboard-based; monocular, stereo, IR |
| [Allan Variance](https://en.wikipedia.org/wiki/Allan_variance) | IMU noise characterization | Used to determine gyro/accel bias instability and random walk |
| [Six-position calibration](https://ieeexplore.ieee.org/document/7967098) | Accelerometer calibration | Place IMU in 6 orientations (±X, ±Y, ±Z) to estimate bias and scale factor |
| [Fluke MET/TEMP II](https://www.fluke.com/en-us/product/calibration-software/fluke-calibration-software/met-temp-ii) | Automated temperature calibration | Commercial; batch testing; calibration certificates |
| [Spektra Dresden](https://www.spektra-dresden.com/en/products/calibration-solutions/software.html) | Vibration sensor calibration | Commercial; integrated sensor database; calibration report generation |
| [Two-point calibration](https://en.wikipedia.org/wiki/Calibration) | General sensor calibration | Establish slope and offset using two known reference points |

---

## Standards & Specifications

| Standard | Scope | Organization | Notes |
|----------|-------|-------------|-------|
| [IEEE 1451](https://standards.ieee.org/ieee/1451/) | Smart Transducer Interface Standards | IEEE | Defines network-capable smart transducers; includes TEDS (Transducer Electronic Data Sheet) |
| [IEC 60751](https://www.iec.ch/) | Industrial Platinum Resistance Thermometers (PT100) | IEC | Defines PT100 accuracy classes (AA, A, B) |
| [IEC 60584](https://www.iec.ch/) | Thermocouples | IEC | Defines thermocouple types (K, J, T, E, N, R, S, B) and tolerances |
| [ISO 11898](https://www.iso.org/standard/64636.html) | CAN Bus | ISO | Road vehicles — Controller area network (CAN) |
| [IEC 61131](https://www.iec.ch/) | Programmable Controllers (includes sensor I/O) | IEC | Industrial automation |
| [SDI-12](https://sdif-12.org/) | Serial Digital Interface at 1200 baud | SDI-12 Support Committee | Geophysical measurements |
| [4–20 mA Current Loop](https://en.wikipedia.org/wiki/Current_loop) | Analog signal transmission | IEC 60381 | Industrial process control; noise-immune; long-distance |
| [Pmod Interface Specification](https://digilent.com/reference/pmod/start) | Peripheral module interface | Digilent | 6-pin or 12-pin connector |
| [Grove Connector](https://wiki.seeedstudio.com/Grove_System/) | 4-pin JST connector | Seeed Studio | VCC, GND, and two signal pins |
| [QWIIC/STEMMA QT](https://www.sparkfun.com/qwiic.html) | 4-pin JST I²C connector | SparkFun / Adafruit | VCC (3.3V), GND, SDA, SCL; plug-and-play I²C sensors |

---

## Reference Material

### Datasheets & Component Search

| Resource | Type | URL |
|----------|------|-----|
| [Octopart](https://octopart.com/) | Component search engine with datasheets | [octopart.com](https://octopart.com/) |
| [FindChips](https://www.findchips.com/) | Component availability and pricing | [findchips.com](https://www.findchips.com/) |
| [LCSC Electronics](https://lcsc.com/) | Component distributor with datasheets | [lcsc.com](https://lcsc.com/) |
| [Digi-Key](https://www.digikey.com/) | Component distributor; parametric search | [digikey.com](https://www.digikey.com/) |
| [Mouser](https://www.mouser.com/) | Component distributor; datasheets and reference designs | [mouser.com](https://www.mouser.com/) |
| [Alldatasheet](https://www.alldatasheet.com/) | Datasheet search engine | [alldatasheet.com](https://www.alldatasheet.com/) |
| [Bosch Sensortec Downloads](https://www.bosch-sensortec.com/products/downloads/) | Official Bosch sensor drivers and datasheets | [bosch-sensortec.com](https://www.bosch-sensortec.com/products/downloads/) |
| [Sensirion Downloads](https://www.sensirion.com/en/downloads/) | Official Sensirion drivers and application notes | [sensirion.com](https://www.sensirion.com/en/downloads/) |
| [TI Sensor Products](https://www.ti.com/sensors/overview.html) | TI sensor product catalog | [ti.com/sensors](https://www.ti.com/sensors/overview.html) |
| [Analog Devices Sensors](https://www.analog.com/en/applications/technology/sensor-signal-conditioning.html) | ADI sensor products and signal conditioning references | [analog.com](https://www.analog.com/en/applications/technology/sensor-signal-conditioning.html) |

### Kernel & Driver Documentation

| Resource | Topic | URL |
|----------|-------|-----|
| [Linux hwmon kernel API](https://docs.kernel.org/hwmon/index.html) | Hardware monitoring kernel subsystem | [docs.kernel.org/hwmon](https://docs.kernel.org/hwmon/index.html) |
| [Linux hwmon sysfs interface](https://github.com/torvalds/linux/blob/master/Documentation/hwmon/sysfs-interface.rst) | sysfs attribute naming convention | [kernel.org](https://github.com/torvalds/linux/blob/master/Documentation/hwmon/sysfs-interface.rst) |
| [Linux I²C subsystem](https://docs.kernel.org/i2c/index.html) | I²C kernel documentation | [docs.kernel.org/i2c](https://docs.kernel.org/i2c/index.html) |
| [Linux SPI subsystem](https://docs.kernel.org/spi/index.html) | SPI kernel documentation | [docs.kernel.org/spi](https://docs.kernel.org/spi/index.html) |
| [Linux Industrial I/O (IIO) subsystem](https://docs.kernel.org/iio/index.html) | IIO kernel subsystem for ADC/DAC sensors | [docs.kernel.org/iio](https://docs.kernel.org/iio/index.html) |
| [Linux thermal subsystem](https://docs.kernel.org/thermal/index.html) | Thermal zone and cooling device sysfs | [docs.kernel.org/thermal](https://docs.kernel.org/thermal/index.html) |
| [Linux CAN/SocketCAN](https://www.kernel.org/doc/html/latest/networking/can.html) | CAN bus kernel networking | [kernel.org](https://www.kernel.org/doc/html/latest/networking/can.html) |
| [lm-sensors ArchWiki](https://wiki.archlinux.org/title/lm_sensors) | lm-sensors configuration and troubleshooting | [wiki.archlinux.org](https://wiki.archlinux.org/title/lm_sensors) |

### Technical Tutorials

| Resource | Topic | URL |
|----------|-------|-----|
| [Adafruit Learning System](https://learn.adafruit.com/) | Sensor wiring guides, code examples, theory | [learn.adafruit.com](https://learn.adafruit.com/) |
| [SparkFun Learn](https://learn.sparkfun.com/tutorials) | Sensor hookup guides, tutorials | [learn.sparkfun.com](https://learn.sparkfun.com/tutorials) |
| [Random Nerd Tutorials](https://randomnerdtutorials.com/) | ESP32/ESP8266 sensor projects | [randomnerdtutorials.com](https://randomnerdtutorials.com/) |
| [DroneBot Workshop](https://dronebotworkshop.com/) | In-depth sensor videos and articles | [dronebotworkshop.com](https://dronebotworkshop.com/) |
| [All About Circuits](https://www.allaboutcircuits.com/) | Electronics fundamentals, sensor interfacing | [allaboutcircuits.com](https://www.allaboutcircuits.com/) |
| [Awesome Embodied AI](https://github.com/fendouai/awesome-embodied-ai) | Bilingual robotics resource guide with original links for sensors, components and perception tools (CC0 list data) | [GitHub](https://github.com/fendouai/awesome-embodied-ai) |
| [SensorWiki](http://www.sensorwiki.org/) | Open knowledge base about sensors | [sensorwiki.org](http://www.sensorwiki.org/) |
| [EEVBlog Forum](https://www.eevblog.com/forum/) | Electronics engineering discussions | [eevblog.com/forum](https://www.eevblog.com/forum/) |
| [Kernel.org Documentation](https://docs.kernel.org/) | Linux kernel subsystem documentation | [docs.kernel.org](https://docs.kernel.org/) |

---

## Contributing

Contributions should include:
- A direct link to the project, repository, or product page
- A factual description of what the tool/sensor does
- Technical specifications where applicable (interface, accuracy, range)
- The license (for open-source projects)

Please open an issue or submit a pull request with additions or corrections.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

This work is dedicated to the public domain under CC0 1.0 Universal.
