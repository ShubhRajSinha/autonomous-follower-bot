# Autonomous Follower Bot (Arduino Uno)

A 4WD object-following robot built with an **Arduino Uno**, **L298N dual H-bridge motor driver**, **HC-SR04 ultrasonic sensor** mounted on a **SG90/MG90S servo**, and **two IR obstacle/target modules**. It maintains a safe following distance, steers toward off-center IR detections, and performs a brief left/right ultrasonic scan when the target leaves the forward window.

## Hardware & Pinout

| Component | Arduino Uno Pin | Notes |
| --- | --- | --- |
| L298N `ENA` | `5` (PWM) | Left motor pair speed |
| L298N `IN1`, `IN2` | `7`, `8` | Left motor pair direction |
| L298N `IN3`, `IN4` | `12`, `13` | Right motor pair direction |
| L298N `ENB` | `6` (PWM) | Right motor pair speed |
| HC-SR04 `TRIG` | `2` | Ultrasonic trigger |
| HC-SR04 `ECHO` | `4` | Ultrasonic echo (25 ms timeout) |
| Servo (`headServo`) | `3` (PWM) | Scans ~45° / 90° / 135° |
| IR Left / Right | `A0` / `A1` | Configurable via `IR_ACTIVE_LOW` |
| Power | 2× 18650 pack | Shared ground across battery, L298N, Uno, and sensors |

## How It Works

1. **Startup check (`RUN_STARTUP_TEST`):** Sweeps the servo (`60°` → `120°` → `90°`) and runs a short forward wheel pulse.
2. **Distance safety stop:** Stops motors if ultrasonic distance is below `MIN_FOLLOW_CM` (`15 cm`).
3. **IR steering:** Pivots/steers toward whichever IR sensor triggers when only one side detects a target.
4. **Follow mode:** Drives forward at `BASE_SPEED` (`160`) when distance is between `MIN_FOLLOW_CM` and `MAX_FOLLOW_CM` (`55 cm`).
5. **Scan fallback:** Stops and pans the ultrasonic sensor left/right to decide a short turn if the target is out of range.

## Tuning Parameters

- `MIN_FOLLOW_CM` / `MAX_FOLLOW_CM`: Follow distance window (`15`–`55 cm`).
- `BASE_SPEED` / `TURN_SPEED`: PWM drive and turn speeds (`0–255`).
- `IR_ACTIVE_LOW`: Set `false` if your IR modules output `HIGH` on detection.
- `RUN_STARTUP_TEST`: Toggle the boot hardware check.

## Known Caveats & Next Improvements

- **IR vs. safety gating:** Currently IR steering is evaluated before checking whether a target is actually within a safe range; gating IR turns on distance helps prevent pivoting into close side obstacles.
- **Scan blocking & no-echo handling:** `pulseIn()` timeouts return `999` and still trigger a blocking servo sweep; adding a distinct no-echo check and hysteresis around `MIN_FOLLOW_CM`–`MAX_FOLLOW_CM` reduces chatter.
- **Power stability:** Servo stalls can dip a shared 5V rail under load—verify common grounds and inspect motor polarity during the startup test before full runs.

## Repository Contents

- `follower_bot.ino` — Main Arduino sketch
- `Automotic bot.png` — Wiring reference diagram
