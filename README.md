# Arduino-Based Traffic Light Control System 🚦

## 1. Project Overview
The Arduino-Based Traffic Light Control System is a simple electronics project that simulates the working of a normal traffic signal using three LEDs: Red, Yellow, and Green.

The Arduino Uno controls the LEDs and changes their states automatically using programmed time delays.

## 2. Objective
The main objective of this project is to understand how an Arduino controls multiple output devices using digital output pins and timing functions.

## 3. Components Required
- Arduino Uno
- Red LED
- Yellow LED
- Green LED
- 3 × 220Ω resistors
- Connecting wires

## 4. Circuit Connections

| LED | Arduino Pin | Connection |
|---|---|---|
| Red LED | D13 | Anode through 220Ω resistor |
| Yellow LED | D12 | Anode through 220Ω resistor |
| Green LED | D11 | Anode through 220Ω resistor |
| All LEDs | GND | Cathode connected to GND |

**Note:** Each LED uses a separate 220Ω resistor. The circuit is connected directly to the Arduino without a breadboard.

## 5. Working Principle

The traffic light operates in a continuous sequence:

1. **Red Light – STOP:** The red LED glows for 5 seconds.
2. **Green Light – GO:** The green LED glows for 5 seconds.
3. **Yellow Light – WAIT:** The yellow LED glows for 2 seconds.

After completing the sequence, the process repeats automatically.

## 6. Arduino Code

```cpp
int redLED = 13;
int yellowLED = 12;
int greenLED = 11;

void setup() {
  pinMode(redLED, OUTPUT);
  pinMode(yellowLED, OUTPUT);
  pinMode(greenLED, OUTPUT);
}

void loop() {
  // Red - Stop
  digitalWrite(redLED, HIGH);
  digitalWrite(yellowLED, LOW);
  digitalWrite(greenLED, LOW);
  delay(5000);

  // Green - Go
  digitalWrite(redLED, LOW);
  digitalWrite(yellowLED, LOW);
  digitalWrite(greenLED, HIGH);
  delay(5000);

  // Yellow - Wait
  digitalWrite(redLED, LOW);
  digitalWrite(yellowLED, HIGH);
  digitalWrite(greenLED, LOW);
  delay(2000);
}
```

## 7. Expected Output

| Traffic Signal | LED Status | Duration |
|---|---|---|
| Red | ON | 5 seconds |
| Green | ON | 5 seconds |
| Yellow | ON | 2 seconds |

The three LEDs glow one after another, creating a repeating traffic signal sequence.

## 8. Applications
- Basic traffic signal simulation
- Arduino programming practice
- Learning digital output control
- Understanding timing and delay functions
- Introduction to embedded systems

## 9. Conclusion
This project demonstrates how an Arduino Uno can control multiple LEDs in a predefined sequence. It provides practical experience with digital output pins, LED interfacing, resistors, and timing functions.

## 10. Tools Used
- Arduino Uno
- Wokwi Online Simulator
- Arduino C/C++ Programming

## 11. Wokwi Online Simulation

The traffic light control system was designed and simulated using Wokwi.

Simulation Link: https://wokwi.com/projects/484536490345953281
