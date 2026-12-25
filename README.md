# Automatic Bell System

ESP32 school/college bell. It reads the time from a DS3231 real-time clock, shows it on a MAX7219 LED matrix and switches a relay at the start of each period.

## Hardware

| Part | ESP32 pin |
|:--|:--|
| MAX7219 matrix (4 modules, FC16) CLK | GPIO 18 |
| MAX7219 DATA | GPIO 23 |
| MAX7219 CS | GPIO 5 |
| Bell relay (active HIGH) | GPIO 4 |
| DS3231 SDA / SCL | GPIO 21 / 22 (ESP32 defaults) |

If the bell runs on mains voltage, use an isolated relay module and have the mains side wired by someone qualified.

## Schedule

| Period | Time | Bell |
|:--|:--|:--|
| 1 | 09:00 | 10 s |
| 2 | 09:15 | 6 s |
| 3 | 10:15 | 6 s |
| 4 | 11:15 | 6 s |
| 5 | 12:15 | 6 s |
| 6 | 13:15 | 10 s |
| 7 | 13:45 | 10 s |
| 8 | 14:35 | 6 s |
| 9 | 15:25 | 6 s |
| 10 | 16:15 | 10 s |

Change the times in `periodStartTimes`. The 10-second periods are chosen in `relayControlTask`. The bell rings every day, including weekends.

## Build

1. Install the ESP32 board package. The sketch compiles on version 2.0.14.
2. Install **MD_Parola**, **MD_MAX72XX** and **RTClib** from the Library Manager.
3. Put `BELL_PAKKA.ino` in a folder named `BELL_PAKKA`, open it and upload to an ESP32 Dev Module.

## Setting the clock

Open the Serial Monitor at 115200 baud with line ending set to Newline. Send `SET`, then the time within 30 seconds:

```
2026 12 25 09 00 00
```

If the display shows `--:--`, the clock lost power. Bells stay off until the time is set.

## How it works

Two FreeRTOS tasks run on separate cores, both covered by the task watchdog: one updates the display (core 0), the other checks the schedule and times the relay (core 1).
