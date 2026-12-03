# Water-Tank-Overflow-Prevention-Using-ESP8266-and-Kiwisiot
Water Tank Overflow Prevention is an IoT-based project designed to monitor water levels inside a storage tank and alert users when the tank

**GitHub Description:** IoT-based water tank overflow prevention system using NodeMCU ESP8266, HC-SR04 ultrasonic sensor, red and green LED indicators, and buzzer alerts with real-time water-level monitoring through KiwisIoT.

# Water Tank Overflow Prevention Using ESP8266 and KiwisIoT

## About the Project

Water Tank Overflow Prevention is an IoT-based monitoring system developed using NodeMCU ESP8266 and an HC-SR04 ultrasonic sensor. The sensor measures the distance between the sensor and the water surface to calculate the tank's water level percentage.

The system uses two LED indicators and a buzzer to provide alerts based on the water level. The green LED indicates normal conditions, while the red LED indicates that the tank is almost full. When the water level reaches the configured full-level threshold, the buzzer activates.

## Component Connections

| Component | NodeMCU Pin |
|---|---|
| HC-SR04 TRIG | D5 |
| HC-SR04 ECHO | D6 |
| Green LED | D1 |
| Red LED | D2 |
| Buzzer | D7 |
| Sensor VCC | VIN |
| Common GND | GND |

**Important:** Use a voltage divider or level shifter for the HC-SR04 ECHO connection to protect the ESP8266's 3.3V GPIO.

## Working Process

1. HC-SR04 measures the water surface distance.
2. ESP8266 calculates water level in centimeters and percentage.
3. Green LED indicates normal water level (0–89%).
4. Red LED activates at 90% or above.
5. Buzzer activates at 95% or above.
6. Sensor readings are transmitted to the KiwisIoT dashboard using Wi-Fi.

## KiwisIoT Dashboard Output

The project connects to the KiwisIoT IoT platform for real-time monitoring.

- Channel 0: Water Level (%)
- Channel 1: Distance (cm)

The dashboard helps users monitor tank conditions remotely and identify high water levels.

## Project Applications

- Smart homes
- Water storage tanks
- Schools and colleges
- Apartments
- Industrial water management

## Conclusion

This project demonstrates how IoT technology can improve water management through real-time monitoring and overflow alerts. NodeMCU ESP8266 and KiwisIoT provide a simple and affordable platform for monitoring water levels and reducing water wastage.

## Project Link:
👉[ https://www.kiwisiot.com/](https://www.hackster.io/prakatheesh2105/water-tank-overflow-prevention-using-esp8266-and-kiwisiot-70fc61)

Learn More

Explore the KiwisIoT platform to connect your IoT devices and build your own real-time monitoring dashboards.

👉 https://kiwisiot.in/
