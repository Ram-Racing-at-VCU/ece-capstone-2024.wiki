## Hardware 
This is a complete reference calculation to use for testing. Actual parameters like PWM frequency and rise/fall times can be adjusted later.

- Gate driver: [DRV8323RS](https://www.ti.com/lit/ds/symlink/drv8323r.pdf) (TI 3-phase smart gate driver, integrated buck regulator, current sense amplifiers, SPI configuration)
- Transistors: [PSMN0R9-25YLD](https://assets.nexperia.com/documents/data-sheet/PSMN0R9-25YLD.pdf) (Nexperia N-Channel MOSFET, integrated Schottky-like diode)
- Motor: [Castle 1406-3800kv](https://www.castlecreations.com/en/castle-1406-sensored-motor-3800kv-060-0071-00) (Modified with custom encoder)
- Encoder: [RMB20 with AM4096](https://www.rls.si/eng/fileuploader/download/download/?d=1&id=135&title=Data+sheet%3A+RMB20+encoder+module+with+AM4096+%28RMB20D04%29) (BC configuration, complementary analog sine outputs, max 60,000 RPM)
- Battery: 3s LiPo

Design Procedure: See DRV datasheet page 63 for the original reference guide.

| Example Design Parameter | Reference | Example Value |
| --- | --- | --- |
| Nominal Supply Voltage | V_M | 11.1 V |
| Supply Voltage Range | V_M | 9.82 - 12.6 V |
| MOSFET total gate charge | Q_g | 89.8 nC |
| MOSFET gate to drain charge | Q_gd | 9.9 nC |
| Target output rise time | t_r | 100 to 300 ns |
| Target output fall time | t_f | 50 to 150 ns |
| PWM Frequency | f_PWM | 45 kHz |
| Buck regulator output voltage | V_VCC | 7.4 V |
| Maximum motor current | I_max | 80 A |
| ADC reference voltage | V_VREF | 3.3 V |
| Winding sense current range | I_SENSE | -40 to 40 A |
| Motor RMS current | I_RMS | 28.3 A |
| Sense resistor power rating | P_SENSE | 2 W |
| System ambient temperature | T_A | 25 C |

## Settings Applied
**1. MOSFET Support**

With sinusoidal commutation: max 111 nC Q_g (with our MOSFET, f_PWM(max) ~ 74 kHz)

**2. I_DRIVE Configuration**

I_DRIVEP > Q_gd / t_r

I_DRIVEN > Q_gd / t_f

I_DRIVEP range: 33 to 99 mA (chose 80 mA)

I_DRIVEN range: 66 to 198 mA (chose 160 mA)

**3. V_DS OCP Configuration**

V_DS_OCP > I_max * R_DS(on)

80 * 0.85e-3 = 0.068 V minimum (chose 0.13 V)

**4. Current Sense Amplifier Configuration**

V_O = 1.4 V
R_SENSE = 2 mOhm

Note: ADC max input is 2.5 V so:

A_Vmax = ((V_vref / 2) - V_SOx) / ( I * R_SENSE) = (1.65 - 2.5) / (-40 * 0.002) = 10.625 (chose 10 V/V)

**5. Buck Regulator**

We used the TI tool to configure this, see the schematic for values.