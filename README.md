# 🌡️ Temperature-Based Buzzer Alert System (Arduino – Wokwi)

## 🏢 Internship Project
**Company:** SARVAGNA INNOVATION PRIVATE LIMITED  
**Task:** Week 3  
**Project Type:** Embedded Systems / Arduino Simulation  

---

## 📌 Project Overview
This project demonstrates a **Temperature-Based Buzzer Alert System** using **Arduino Uno**.  
The system continuously monitors temperature using a **DHT22 temperature sensor** and activates a **buzzer** when the temperature exceeds a predefined threshold.

The project is simulated using the **Wokwi Online Arduino Simulator**.

---

## 🎯 Objective
- To monitor temperature using a sensor
- To trigger a buzzer alert when temperature exceeds **30°C**
- To understand sensor interfacing with Arduino
- To simulate embedded systems using Wokwi

---

## ⚠️ Important Note
> The LM35 temperature sensor mentioned in the task document is not available in the Wokwi simulator.  
> Therefore, the **DHT22 temperature sensor** is used to simulate the same functionality.

---

## 🛠️ Components Used
- Arduino Uno  
- DHT22 Temperature Sensor  
- Buzzer  
- Jumper Wires  
- Wokwi Online Simulator  

---

## 🔌 Circuit Connections

### DHT22 Sensor
| DHT22 Pin | Arduino Pin |
|----------|-------------|
| VCC | 5V |
| DATA | Digital Pin 2 |
| GND | GND |

### Buzzer
| Buzzer Pin | Arduino Pin |
|-----------|-------------|
| Positive | Digital Pin 8 |
| Negative | GND |

---

## 💻 Arduino Code

```cpp
#include <DHT.h>

#define DHTPIN 2
#define DHTTYPE DHT22
#define BUZZER 8

DHT dht(DHTPIN, DHTTYPE);

void setup() {
  pinMode(BUZZER, OUTPUT);
  Serial.begin(9600);
  dht.begin();
}

void loop() {
  float temperatureC = dht.readTemperature();

  if (isnan(temperatureC)) {
    Serial.println("Failed to read from DHT sensor");
    return;
  }

  Serial.print("Temperature: ");
  Serial.print(temperatureC);
  Serial.println(" °C");

  if (temperatureC > 30) {
    digitalWrite(BUZZER, HIGH);
    Serial.println("Buzzer ON");
  } else {
    digitalWrite(BUZZER, LOW);
    Serial.println("Buzzer OFF");
  }

  delay(2000);
}
