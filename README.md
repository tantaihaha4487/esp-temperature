# ESP Temperature + Humidity (DHT22) Project

This project reads temperature and humidity from a DHT22 sensor using an ESP32 (esp32doit-devkit-v1) and prints values over Serial.

## Hardware

- ESP32 development board (esp32doit-devkit-v1)
- DHT22 sensor module (or DHT11 with code changes)
- 5v and GND from ESP32
- Data pin connected to GPIO 4
- 10K pull-up resistor (if needed)

### Wiring

- DHT VCC -> ESP32 5v
- DHT GND -> ESP32 GND
- DHT DATA -> ESP32 GPIO 4
- Optional: 10K resistor between DATA and VCC

## Software Setup

1. Install Visual Studio Code.
2. Install PlatformIO extension.
3. Open this folder in VS Code.
4. Ensure `platformio.ini` has the correct environment for `esp32doit-devkit-v1`.
5. Build and upload:
   - Use PlatformIO Build (check mark)
   - Use Upload (arrow)
   - Use Monitor to see serial output

## Project Files

- `src/main.cpp`: main firmware code using DHT library
- `platformio.ini`: board and environment config

## Running

1. Connect your ESP32 via USB.
2. Build and upload from PlatformIO.
3. Open serial monitor at `115200` baud.
4. You should see output like:

```
Temp: 24.80 C  Humidity: 55.30
```

## Troubleshooting

- If output says `Read failed`, check wiring and sensor power.
- Ensure the data pin constant matches your wiring (`#define DHTPIN 4`).
- If using DHT11, change `DHTTYPE DHT22` to `DHT11`.

## Tips

- Keep the sensor away from heat sources during testing.
- Use stable 3.3v power for accurate readings.

---

If you want, I can also add a brief `README.md` in `include/` and `lib/` with quick guidance for this project structure.