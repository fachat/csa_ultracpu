# Errata

## Rev 3.0A and 3.1A

- Many SD-Cards do not work in the on-board micro SD slot (J2). Will be fixed in 3.1B. The rework has been tested on a 3.0A:
  - add a 10k pull-up to 3.3V on U2 pin 9 (DAT0). This is the most important one, the card did not work without it
  - cut the trace at U2 pin 4, and connect pin 4 to GND, so that the clock is always passed to the card
  - add 10k pull-ups to 3.3V on U2 pin 3 (CMD) and U2 pin 11 (DAT3)
  - see "On-board SD-Card slot" in the [README](../README.md) for the details

## Rev 2.1A and later

- The DAC audio output is not linear. See "Audio quality" in the [README](../README.md)
