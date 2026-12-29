## Real-Time Occupancy-Based Automated Light Control Using IoT
An IoT-based smart lighting system that automatically controls room lighting based on real-time human occupancy, helping to reduce unnecessary electricity consumption in classrooms, laboratories, and other indoor environments.

## About
Real-Time Occupancy-Based Automated Light Control Using IoT is a project designed to automate lighting systems using occupancy detection and IoT technology. Traditional lighting systems often depend only on motion detection, which may turn off lights when a person remains seated without movement. This project addresses this limitation by combining bidirectional people counting and motion detection.

The system uses two IR sensors to detect the entry and exit of people and maintain the occupancy count. A PIR sensor detects human movement, while a BH1750 light sensor measures the ambient light intensity. An ESP32 microcontroller processes the sensor information and controls the electrical bulb through a relay module.

The system is integrated with the Blynk IoT platform to provide real-time monitoring and remote control of occupancy count, motion status, bulb status, and ambient light intensity.

## Features
1.Implements bidirectional people counting using two IR sensors.

2.Uses PIR sensor-based motion detection to confirm human activity.

3.Automatically controls room lighting based on occupancy and motion conditions.

4.Measures ambient light intensity using the BH1750 sensor.

5.Uses ESP32 as the main microcontroller for sensor processing and automation.

6.Integrates Blynk IoT for real-time monitoring and remote control.

7.Provides manual occupancy count correction and bulb override through the cloud dashboard.

8.Stores occupancy count in ESP32 flash memory for recovery after power interruptions.

9.Uses a non-blocking state-machine approach for reliable entry and exit detection.

10.Includes relay anti-chattering logic to prevent frequent switching.

## Requirements

* Operating System: Windows 10/11, Linux, or macOS for Arduino IDE compatibility.
* Development Environment: Arduino IDE 2.3.11 for programming and uploading code to the ESP32.
* Microcontroller: ESP32 Development Board with built-in Wi-Fi connectivity.
* Sensors: Two IR obstacle sensors for entry and exit detection, one PIR sensor for motion detection, and one GY-30 (BH1750) sensor for ambient light measurement.
* Actuation: 5V single-channel relay module for controlling the AC bulb.
* IoT Platform: Blynk IoT for cloud-based monitoring and remote control.
* Programming Language: Embedded C++.
* Libraries: Blynk Library and BH1750 Library.
* Communication: 2.4 GHz Wi-Fi network for connecting the ESP32 to the Blynk cloud.
* Power Supply: 5V supply for IR sensors, PIR sensor, and relay module; 3.3V supply for BH1750.
* Additional Components: Breadboard, jumper wires, AC bulb, and bulb holder.
* Version Control: Git and GitHub for project development and code management.
* IDE: Visual Studio Code can be used for additional documentation and project management.

## System Architecture
The proposed system consists of three main layers: Sensing Layer, Processing Layer, and Actuation and Cloud Layer.

The sensing layer collects information from the IR sensors, PIR sensor, and BH1750 sensor. The processing layer uses the ESP32 to calculate occupancy, filter motion signals, and determine the lighting condition. The actuation and cloud layer controls the bulb through a relay and sends real-time information to the Blynk IoT platform.

<img width="1160" height="955" alt="Untitled (2)" src="https://github.com/user-attachments/assets/44231b1b-1dd4-470e-b770-e7bd72a92e5a" />


## Output

<!--Embed the Output picture at respective places as shown below as shown below-->
#### Output 1 - Hardware Prototype
The hardware prototype consists of an ESP32 development board, two IR sensors, a PIR sensor, a BH1750 light sensor, and a relay module connected to an AC bulb.
<img width="1479" height="1296" alt="WhatsApp Image 2026-12-10 at 11 07 22 AM (1)" src="https://github.com/user-attachments/assets/61d0930c-51f8-4b8e-9fa5-237d06b2e05b" />

#### Output 2 - Automatic Light Control
The relay automatically switches the connected bulb ON or OFF based on the occupancy count and recent motion detection.
Detection Accuracy: 96.7%
Note: These metrics can be customized based on your actual performance evaluations.
<img width="899" height="1599" alt="WhatsApp Image 2026-12-29 at 13 50 01" src="https://github.com/user-attachments/assets/f854506a-0a8a-4e46-a839-89bcb66dfc93" />

#### Output 3 - Blynk IoT Dashboard

The Blynk dashboard displays the real-time occupancy count, bulb status, PIR motion status, and ambient light intensity. It also provides remote control options for correcting the occupancy count and overriding the bulb.

<img width="658" height="736" alt="WhatsApp Image 2026-12-29 at 13 52 53" src="https://github.com/user-attachments/assets/7d0b63a1-b6e4-4813-b793-251888595996" />

<img width="706" height="730" alt="WhatsApp Image 2026-12-29 at 13 52 53 (1)" src="https://github.com/user-attachments/assets/b5663aab-d1ed-422b-afad-5ca1f5fe35a4" />

## Results and Impact
The Real-Time Occupancy-Based Automated Light Control System provides an intelligent approach to managing electricity consumption through occupancy-based lighting automation. By combining bidirectional people counting with motion detection, the system overcomes certain limitations of traditional PIR-only lighting systems.

The implemented prototype successfully demonstrated automatic bulb control, occupancy monitoring, ambient light measurement, and remote monitoring through the Blynk IoT platform.

This project can be applied in classrooms, laboratories, offices, and other indoor environments where automated lighting management is required. It provides a foundation for future developments in smart buildings, energy-efficient lighting systems, and IoT-based automation.

## Articles published / References
1. P. L. Chong, D. Ismail, P. K. Ng, F. Y. Kong et al., "A TRIZ approach for designing a smart lighting and control system for classrooms based on counter application with dual PIR sensors," Sensors, vol. 24, no. 4, Art. no. 1177, 2024.
2. F. J. Montalbo and E. Enriquez, "An IoT Smart Lighting System for University Classrooms," in Proc. 2020 International Symposium on Educational Technology (ISET), 2020, pp. 3–7, doi: 10.1109/ISET49818.2020.00011.
3. G. Sasikala et al., "Intelligent smart lighting energy efficiency system for occupancy," 7th International Conference on Inventive Material Science and Applications (ICIMA), May 2025, doi: 10.1109/ICIMA64861.2025.11073969.
4. J. W. Choi, X. Quan, and S. H. Cho, "Bi-directional passing people counting system based on IR-UWB radar sensors," IEEE Internet of Things Journal, vol. 5, no. 2, pp. 512–522, Apr. 2018, doi: 10.1109/JIOT.2017.2714181.
5. DEV Community, "Arduino Uno IR sensors Bidirectional visitor counter."
6. "Multi-mode passive infrared occupancy sensor system for energy saving application," U.S. Patent 9,739,498.
7. A. Manonmani, A. M. Boopathi, V. A. Rani, A. Rithubarnika, H. G. Priya, and A. Varshaleela, "IoT Based Home Automation Control using Feedback System," in Proc. 2024 International Conference on IoT Based Control Networks and Intelligent Systems (ICICNIS), 2024, pp. 464–468, doi: 10.1109/ICICNIS64247.2024.10823290.
8. J. Gracewell, S. Vedeepya, and S. Jeevith, "Case study on implementation of Li-Fi technologies in controlling home appliances using IoT," AIP Conference Proceedings, vol. 3159, no. 1, Art. no. 030011, 2025, doi: 10.1063/5.0247319.




