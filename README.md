🔋 Smart Battery Monitoring with ESP8266 (WiFi + Web Dashboard)

I recently built a Battery Voltage & Percentage Monitoring System using an ESP8266 NodeMCU and a voltage divider sensor. The system creates its own WiFi hotspot — just connect to it and you’ll see a neat web dashboard with live battery status, percentage, and voltage readings.

This project is especially useful for monitoring 12V Lead-Acid batteries (UPS, solar, inverters, robotics) or Li-ion packs (DIY power banks, e-bikes, IoT projects).


⚡ Features

📡 ESP8266 WiFi hotspot (no internet required).

🌐 Web dashboard with % level, colored battery bar, and real-time voltage.

🔋 Auto-calculation of battery percentage based on calibrated min/max voltages.


📐 Voltage Divider Ratio – Explained

Since ESP8266’s ADC (A0 pin) can only read 0–3.3V, but our batteries are higher (12V+), we must scale down using a voltage divider (two resistors).

Formula:

Vout = Vin x R2/R2+R1

So the Voltage Divider Ratio is:

Divider Ratio = Vin/Vout


✅ Example 1: 12V Lead-Acid Battery

Max voltage under load ≈ 12.4V

ESP8266 ADC max = 3.3V

Divider ratio needed = 12.4 ÷ 3.3 ≈ 3.76

Choose resistors (close ratio):

R1 = 33kΩ, R2 = 10kΩ → Ratio ≈ 4.3

use value of resistor from voltage sensor module.

Safe for ESP8266, just calibrate in code.


✅ Example 2: 3S Li-ion Pack (3 × 4.2V = 12.6V max)

Max voltage = 12.6V

Divider ratio needed = 12.6 ÷ 3.3 ≈ 3.82

Use same resistor values (33kΩ + 10kΩ).


✅ Example 3: Single Li-ion Cell (4.2V max)

Max voltage = 4.2V

Divider ratio needed = 4.2 ÷ 3.3 ≈ 1.27

Use smaller divider, e.g. R1 = 2.2kΩ, R2 = 3.3kΩ → Ratio ≈ 2.5

(Safer for spikes, then calibrate in code).




🖥️ Web Dashboard 

Battery bar indicator (Green > 75%, Yellow > 40%, Red < 40%).

Voltage + Percentage shown clearly.

Auto-refresh every 10 seconds.

component needed:
esp8266.
voltage sensor module.
jumper wires.

WEB ADDRESS:
http://192.168.4.1

wiring:
vcc-3.3v
GND-GND
SIG/OUT-A0

WIFI CONFIGURATION:(default)
ssid:Battery Monitor.
pass:12345678
you can change password in the code.

💻 Arduino Code

📎 I’ve uploaded the full code https://lnkd.in/erUWei6w

(Code space in LinkedIn is limited, so I’ve shared externally).

🚀 Applications

Solar power systems

UPS / Inverter monitoring

E-bike & robotics

IoT battery-powered devices

👉 This project taught me a lot about voltage divider math, ADC calibration, and web-based IoT dashboards.
