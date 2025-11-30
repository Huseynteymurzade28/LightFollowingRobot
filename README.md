# Light Following Robot

A simple autonomous robot project that detects light intensity and moves towards the brightest light source. Built with Arduino and PlatformIO.

## 🤖 How It Works

The robot uses three Light Dependent Resistors (LDRs) mounted on the front (Left, Center, Right) to detect light levels.

- **Go Straight:** If the center sensor detects the most light.
- **Turn Left:** If the left sensor detects the most light.
- **Turn Right:** If the right sensor detects the most light.

## 🛠️ Hardware Requirements

- Arduino Uno (or compatible board)
- Motor Driver Module (e.g., L298N)
- 2x DC Motors with wheels
- 3x LDRs (Light Dependent Resistors)
- 3x 10kΩ Resistors (for voltage dividers with LDRs)
- Chassis, Battery, and Jumper Wires

## 🔌 Pin Configuration

| Component       | Arduino Pin |
| --------------- | ----------- |
| **Left Motor**  |             |
| Input 1         | D2          |
| Input 2         | D4          |
| Enable 1        | D11         |
| **Right Motor** |             |
| Input 3         | D7          |
| Input 4         | D3          |
| Enable 2        | D12         |
| **Sensors**     |             |
| Center LDR      | A0          |
| Left LDR        | A1          |
| Right LDR       | A2          |

## 🚀 Getting Started

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   ```
2. **Open in VS Code:**
   Ensure you have the [PlatformIO IDE](https://platformio.org/) extension installed.
3. **Build and Upload:**
   Connect your Arduino board and click the "Upload" button in the PlatformIO toolbar.

## 📄 License

This project is open source.
