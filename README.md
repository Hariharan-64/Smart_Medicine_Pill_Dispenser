# Smart_Medicine_Pill_Dispenser
An ESP32-based smart medicine dispensing system with servo-controlled compartments, IR-based hand detection, DFPlayer audio reminders, DS3231 RTC scheduling, LCD display, and web dashboard for tracking compliance with 1-minute intake windows and automatic timeout handling.

# Smart Medicine Pill Dispenser

An ESP32-based medicine dispenser with servo-controlled lid compartments, IR-based intake detection, DFPlayer audio reminders, a 16×2 LCD, and a web dashboard that tracks dose compliance.

## Features
- Four dose slots per run: Morning, Afternoon (before food), Afternoon (after food), and Night
- Servo-controlled lid per compartment (three servos; the afternoon servo serves both afternoon doses)
- LED indicators for before-food and after-food doses
- IR sensor detects the hand to confirm intake; the lid closes 5 seconds after detection
- Audio reminder via DFPlayer Mini, repeated every 20 seconds while waiting
- 60-second window per dose; if no intake is detected, the dose is marked missed and the lid closes
- DS3231 RTC provides IST time on the LCD and dashboard
- Web dashboard showing taken/missed status per slot, auto-refreshing every 10 seconds

## Hardware
| Component | Qty | Purpose |
|---|---|---|
| ESP32 DevKit V1 | 1 | Controller |
| DS3231 RTC (HW-084) | 1 | Timekeeping with battery backup |
| 16×2 LCD with I2C module | 1 | Date, time, and status messages (address 0x27) |
| DFPlayer Mini (MP3-TF-16P) | 1 | Audio playback from microSD |
| Speaker 8Ω, 0.5W | 1 | Connected directly to the DFPlayer |
| SG90 servo | 3 | Lid control |
| IR proximity sensor | 3 | Hand detection |
| LED | 2 | Before-food and after-food indicators |
| 1KΩ resistor | 2 | LED current limiting |
| 1.1KΩ resistor | 1 | Series resistor on DFPlayer RX line |
| microSD card (FAT32) | 1 | Audio storage |

## Pin Configuration
| Function | ESP32 GPIO |
|---|---|
| I2C SDA (RTC, LCD) | 21 |
| I2C SCL (RTC, LCD) | 22 |
| DFPlayer RX (via 1.1KΩ) | 17 (TX2) |
| DFPlayer TX | 16 (RX2) |
| Servo Morning | 13 |
| Servo Afternoon | 12 |
| Servo Night | 14 |
| IR Morning | 34 |
| IR Afternoon | 35 |
| IR Night | 32 |
| LED Before Food | 26 |
| LED After Food | 25 |

## Setup
1. Install the libraries in the Arduino IDE: RTClib, LiquidCrystal_I2C, ESP32Servo, and DFRobotDFPlayerMini.
2. Format the microSD card as FAT32 and create an `mp3` folder containing `0005.mp3`. The firmware plays track 5 for every reminder.
3. Enter your WiFi name and password in the `.ino` file.
4. Set the RTC time: uncomment one `rtc.adjust(...)` line, upload, then comment it out and upload again.
5. Power on. When WiFi connects, the LCD shows the device IP. Open that address in a browser to view the dashboard.

## How It Works
On boot, the device runs the four doses in order: Morning, Afternoon (before food), Afternoon (after food), and Night. For each dose, the lid opens, the reminder plays, and the device waits for the IR sensor to detect the hand. Dispensing works without WiFi; the dashboard is available only when connected.

## Future Improvements
- Trigger each dose at its scheduled RTC time instead of running them in sequence on boot
- Store dose history so the dashboard survives reboots
