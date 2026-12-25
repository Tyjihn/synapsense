# SynapSense

A wrist-worn seizure alert prototype for the XIAO nRF52840 Sense. It uses FFT and motion thresholds to detect sustained, rhythmic shaking and sends an alert to a phone over Bluetooth Low Energy.

**Educational prototype, not a medical device.** Tested only with simulated motion, not real seizures.

🔗 **View project page:** [tyjihn.github.io/synapsense.html](https://tyjihn.github.io/synapsense.html)

The project follows the course FFT and BLE quick-start guide. It uses the XIAO Sense board definition, arduinoFFT, and the Bluefruit library included with the board core.

## Run it

1. Open this folder in VS Code with PlatformIO.
2. Connect the board with a USB-C data cable. Leave the battery disconnected for the first test.
3. Click **Build**, then **Upload**.
4. In nRF Connect, find **SynapSense** and connect. Turn on notifications for the characteristic with UUID `53594E50-0002-4B4C-8000-00805F9A34FB`. If the app displays incoming bytes in hex, switch the display format to text.
5. The blue LED indicates startup and initial monitoring. Hold the board securely and rotate your wrist back and forth about three times per second for about ten seconds. The LED turns red when the board sends `SEIZURE ALERT` and green when the score returns to zero. Green remains on during subsequent monitoring until another alert.
6. After an alert, hold still until the LED turns green before repeating the test.
7. Try standing still, walking, brushing your teeth, and making one quick movement. Compare the results with the simulated shaking trial before adjusting the thresholds in `src/main.cpp`.

## What the code does

- The board reads all three accelerometer and all three gyroscope axes together at a target rate of 64 Hz and keeps the latest 128 samples per axis.
- Once per second, the detector checks the latest two seconds of data. A 128-point FFT on each accelerometer axis provides the dominant shaking frequency. The detector also checks for enough acceleration and enough variation in wrist rotation.
- The score rises by one when all three checks pass and falls by one when any check fails. The red LED indicates an active alert and the board attempts one BLE notification when the score reaches eight. It rearms when the score returns to zero.

## Limitations

The thresholds are starting values for a classroom demonstration and have not been clinically validated.
