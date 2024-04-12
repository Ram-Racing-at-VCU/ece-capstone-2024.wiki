**ECE 24-404 Official Wiki**
**"Optimizing Motor Control for Electric Vehicles"**

@cable @david @derek do stuff here...

Board turn-on procedure:
1. Disconnect the lab power supply from the board. Remove the Nucleo completely.
2. Turn on the power supply and set it to 12.6v
3. Connect it to the 2-pin header near the top of the board, labeled J5
4. Verify the current is low, without the Nucleo it should be practically zero
5. Measure the output voltage of the 3-pin header adjacent to the 2-pin one, being careful not to short anything. It should read 7.4 volts
6. Attach the Nucleo with the USB connector facing downwards, away from the headers. Verify the current consumption is still low and that the bottom 3 test points read -3.3v, 1.24v, and 1.24v
7. Connect the USB cable to the nucleo AFTER the nucleo is powered on
8. After testing, disconnecting USB, then turn off the power supply

Nucleo-G431KB Board Pinout:
![image](https://github.com/Ram-Racing-at-VCU/ece-capstone-2024/assets/87318838/9526b83e-3f61-4436-a3ba-1887dff1a440)
