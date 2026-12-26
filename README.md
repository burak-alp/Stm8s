# STM8S • ADC threshold and wake-up timing

A small firmware experiment for the **STM8S001J3**. The program samples ADC1, checks a threshold and changes how many wake-up cycles it waits before checking again. An LED makes the low-reading branch visible without a debugger.

[Read the firmware](main.c) · [Open the IAR project](test.ewp)

## What happens on each pass

| ADC reading | LED on PC3 | Calls to `halt()` |
| --- | --- | ---: |
| 0–100 | Three pulses | 60 |
| Above 100 | No pulses | 2 |

The firmware configures PD6 as an input and selects ADC1 channel 6. The auto wake-up unit uses `AWU_TIMEBASE_2S`. The table describes the programmed branches. Actual sleep intervals depend on the clock and the wake source.

## Build and inspect

1. Open [test.eww](test.eww) in IAR Embedded Workbench for STM8. Check the device, include paths and STM8S Standard Peripheral Library paths for your installation.
2. Build from source and watch `adcValue` in the debugger. Check the PC3 output while moving the input across the threshold.
3. Measure the wake interval separately from the LED pulses. The LED delay uses a busy loop and has no calibrated time base.

## Next bench check

The current routine starts a conversion and reads the result immediately. Check the end-of-conversion flag before consuming a sample when adapting this example. Confirm the selected input and pin mapping against your own target before connecting a sensor.
