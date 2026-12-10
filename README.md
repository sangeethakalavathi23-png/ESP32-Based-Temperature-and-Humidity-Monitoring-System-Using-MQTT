## ESP32-Based Temperature and Humidity Monitoring System Using MQTT

## Project Overview

This project demonstrates a Wi-Fi-enabled temperature and humidity monitoring system using an ESP32 development board and a DHT22 sensor.

The ESP32 reads real-time temperature and humidity data from the DHT22 sensor and publishes the sensor readings to an MQTT broker using Wi-Fi connectivity.

The published data is monitored through the HiveMQ WebSocket Client. The project also demonstrates Wi-Fi and MQTT reconnection, allowing sensor data publishing to resume after network connectivity is restored.

## Objectives

- Interface the DHT22 sensor with ESP32.
- Measure temperature and humidity.
- Establish Wi-Fi connectivity using ESP32.
- Implement MQTT communication for sensor data transmission.
- Publish sensor readings to an MQTT broker.
- Monitor incoming messages through an MQTT WebSocket client.
- Test network disconnection and reconnection.

## Components and Technologies Used

**Hardware / Simulation Components**
- ESP32 Development Board
- DHT22 Temperature and Humidity Sensor

**Software and Technologies**
- Arduino IDE
- Arduino C/C++
- Wokwi Simulator
- Wi-Fi
- MQTT Communication Protocol
- HiveMQ MQTT Broker
- HiveMQ WebSocket Client

## Working Principle

1. The DHT22 sensor measures the surrounding temperature and humidity.
2. ESP32 reads the sensor values.
3. ESP32 connects to a Wi-Fi network.
4. The ESP32 establishes an MQTT connection with the MQTT broker.
5. Temperature and humidity readings are published to the configured MQTT topic.
6. The HiveMQ WebSocket Client subscribes to the same topic and displays the received sensor data.
7. When Wi-Fi or MQTT connectivity is interrupted, the reconnection mechanism attempts to restore communication.
8. After reconnection, sensor data publishing resumes.

## MQTT Configuration

**MQTT Broker:** HiveMQ

**MQTT Topic:**
```text
/task01/esp32/dht22/demo
```

**Communication Flow:**

DHT22 Sensor → ESP32 → Wi-Fi → MQTT Broker → HiveMQ WebSocket Client

## Key Features

- Real-time temperature monitoring.
- Real-time humidity monitoring.
- Wireless sensor data transmission.
- MQTT-based publish/subscribe communication.
- Network reconnection handling.
- Live sensor data monitoring.

## Project Demonstration

The project demonstration video and screenshots are included in this repository to show the sensor readings, MQTT communication, and reconnection functionality.

## Learning Outcomes

Through this project, I gained practical knowledge of:

- ESP32 Wi-Fi connectivity.
- DHT22 sensor interfacing.
- MQTT publish and subscribe mechanisms.
- MQTT broker configuration.
- Wireless communication in embedded systems.
- Network reconnection handling.
  
## Project Demo Video
https://drive.google.com/drive/folders/1HXLsJCnqRYVpmdu0eOYqPUXNrnHgNcX3?usp=sharing

## Author

**Sangeetha R**



