# StandBy Unit (SBU)

The SBU is a microcontroller (AtTiny 816) that is connected to the BananaPi/[[BCU]] by uart.

It

- controls the power path 
  - switches on/off the 5V Voltage Regulator that powers the [[BCU]] and the Display Backlight
  - controls the Switch that connects the [[BCU]] to the 5V rail
  - can therefore cut the power to the BananaPi and initiate bootup
- takes an amount of time and powers the [[BCU]] after this time has elapsed
- controls the Display