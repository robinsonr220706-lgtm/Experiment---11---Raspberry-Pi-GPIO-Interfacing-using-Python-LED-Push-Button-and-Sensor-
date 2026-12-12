# Experiment---11---Raspberry-Pi-GPIO-Interfacing-using-Python-LED-Push-Button-and-Sensor-
# Raspberry-Pi-GPIO-Interfacing-using-Python-LED-Push-Button-and-Sensor
## AIM :
To interface an LED, push button and PIR motion sensor with Raspberry Pi GPIO pins using Python programming and observe their operation.

## REQUIREMENTS:
Hardware:
1. Raspberry Pi (with GPIO header)
2. LED
3. 220 Ω resistor
4. Push button
5. HC-SR501 PIR motion sensor
6. Breadboard
7. Jumper wires
8. Power supply for Raspberry Pi
Software:
1. Raspberry Pi OS
2. Python 3
3. GPIO Zero Python library
4. Thonny Python IDE or terminal

## DIAGRAM:

## PROGRAM:

import RPi.GPIO as GPIO
import time

# GPIO pin definitions (BCM numbering)
LED = 17
BUTTON = 27
LDR = 22

GPIO.setmode(GPIO.BCM)
GPIO.setwarnings(False)

# Pin configuration
GPIO.setup(LED, GPIO.OUT)
GPIO.setup(BUTTON, GPIO.IN, pull_up_down=GPIO.PUD_UP)
GPIO.setup(LDR, GPIO.IN)

print("Raspberry Pi GPIO Interfacing Started")

try:
    while True:

        # Push button control
        if GPIO.input(BUTTON) == GPIO.LOW:
            GPIO.output(LED, GPIO.HIGH)
            print("Button Pressed - LED ON")
        else:
            GPIO.output(LED, GPIO.LOW)

        # LDR sensor reading
        if GPIO.input(LDR) == GPIO.LOW:
            print("Dark Condition Detected")
        else:
            print("Bright Condition Detected")

        time.sleep(1)

except KeyboardInterrupt:
    print("Program Stopped")

finally:
    GPIO.output(LED, GPIO.LOW)
    GPIO.cleanup()


## OUTPUT:
- Pressing the push button turns ON the LED.
- Releasing the button turns OFF the LED.
- Covering the LDR detects darkness.
- Exposing the LDR to light detects brightness.

## RESULT:
Thus, the LED, push button and LDR sensor were successfully interfaced with Raspberry Pi GPIO pins using Python programming, and their operations were verified.
