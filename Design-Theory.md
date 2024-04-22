Insert information about why we chose our design, and why we decided against other designs.

Our motor controller design is composed of three main components. Firstly, the theoretical performance of the PCB. Next, the theoretical performance of our software. Thirdly, the real-world performance of the complete design

## Computational Methods
In order to design the circuit, we combined several complementary computational methods. Firstly, we created niche calculations/simulations for specific uses.
In order to design the circuit, we combined several complementary computational methods. Firstly, we created niche calculations/simulations for specific uses. This includes:

* Theoretical THD calculations. This is THD as a function of switching frequency. We created a MATLAB script to calculate this effect, then ported said script to Python and expanded upon it.
* Power-stage efficiency/thermal loss. This is both power loss and expected temperature rise both as a function of switching frequency, load, and input gate voltage. We used an Excel spreadsheet for this calculation.
* Signal distortion as a function of computation speed. This will help us evaluate the real-time requirements of our software. This algorithm was written and tested in Python. This algorithm allowed us determine how many times per second (and by extension, max calculation time) the control loop must be evaluated. This establishes a hard limit on how complex our control algorithms can be and showed the potential advantage of optimizing the calculation speed.

The next set of calculations is aided by professional CAD/simulation software.


## Nucleo Design Changes
* Removed 0 Ohm solder bridge resistors for the UART
* Removed D13 solder bridge SB12