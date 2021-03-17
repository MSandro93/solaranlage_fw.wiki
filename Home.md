**Baseclock:**<br/>
* 7.3728 Mhz
<br/>
<br/>

**Peripheral usage:**<br/>

* TIM1 (16 bit): _timeout-timer_
  * responsible for switching the device back off (state 1) if no user input occures for 10s (precisely: 9.103 s)
  * mode: normal
  * prescaler: 1024
  * not freerunning
  * overflow:
    * if the delta of temperature (hyseresis for reglator) was changed by user, it is updated in EEPROM.
    * resets state mashine to state 1. (showing current temperatures)
    * disables counter and sets it to 0 to prevent free running.

* TIM0 (8 bit): _refresh-timer_
  * responsible for updating the 7-segment displays (multiplexing of 2x3 digits)
  * mode: normal
  * prescaler: 256
  * overflow: draws next digit every 10 ms (precisely: 8.889 ms). Starts with the first digit, after reaching the sixth.

* TIM2 (8 bit): _sampling-timer_
  * responsible for sampling the temperature sensors every 2 seconds (precisely: 2.196 s)
  * mode: Fast PWM (for pump control)
  * prescaler: 32
  * overflow: counter is increased, until it reaches 1807. Than the temperature sensors get sampled. -> temeprature sampling every 1.999 s.

* GPIOs
  * PORT B[0:7]: 7-segment control
  * PORT A[2:7]: multiplexing lines for the 6 7-segment digits

* ADC<br/>
  Remark: 120°C are projected to 80% of FSC range.
  * CH0: analog voltage, representing the temperature at the **roof** sensor.
  * CH1: analog voltage, representing the temperature at the **boiler** sensor.