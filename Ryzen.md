# Overclocking

I sometimes obsess over efficiency and speed and things.

## Zen 3

### Core

#### PBO

- PPT: 250 W
- TDC: 145 A
- EDC: 195 A
	- above 200 makes it unhappy and slower
- THM: 88C
- Scalar: <= 2x

#### Curve Optimizer

- Max CPU Boost Clock Override: 25MHz
- -14, +02, -12, -30, -28, -27, -03, -00
- -18, -12, -25, -08, -20, -14, -26, -12

##### Stability

200 hours CoreCycler (~12hr per core)

##### Wiggle Room

Untested configurations that could be stable:

- core 02: -13
- core 04: -29, -30?
- core 05: -29, -28
- core 06: -4?
- core 08: -19
- core 10: -2
- core 11: -9
- core 12: -21
- core 14: -27
- core 15: -13

#### Voltages

- VCore: Normal (1.2V)
- DVID: +0.0V

#### LLC

- VCore: Turbo
- SOC: High
- VCore Current Protection: Turbo
- PWM Phase: eXm

### CTR Diagnostic

An archive of relevant results from CTR.

```
BIOS ver F32 SMU ver. 56.40.00
TABLE ver. 3672068
DRAM speed 2133 MHz
04/27/2021

Your CPU is SILVER SAMPLE
```

#### VF Curve

##### Default Curve Coefficients

- 34 CPPC 208
- 35 CPPC 212
- 27 CPPC 185
- 28 CPPC 194
- 27 CPPC 190
- 30 CPPC 199
- 33 CPPC 203
- 34 CPPC 212
- 07 CPPC 158
- 14 CPPC 176
- 04 CPPC 154
- 11 CPPC 167
- 00 CPPC 149
- 10 CPPC 163
- 12 CPPC 172
- 17 CPPC 181

##### AVX Light

- Succeeded tests
	- CCX1 4750MHz @ 1.238V
	- CCX2 4475MHz @ 1.238V
	- CCX1 4800MHz @ 1.250V
	- CCX2 4525MHz @ 1.250V
- Failed tests
	- CCX2 4550MHz @ 1.250V
	- CCX1 4775MHz @ 1.244V
	- CCX2 4500MHz @ 1.244V
	- 4375MHz @ 1.163V
- Recommended settings
	- CCX1 4725MHz @ 1.238V
	- CCX2 4450MHz @ 1.238V
	- 4150MHz @ 1.100V
	- 4400MHz @ 1.250V
	- 3950MHz @ 1.000V
	- CCX delta: 200 (theoretical max 225)

### FCLK

#### 1900MHz

Appears stable for the most part with F32/F33?

#### 1933MHz

WHEA very unhappy on F32 and F33j, but F33 seems preliminarily okay?

### Memory Speed/Timings

4x8GB SR Samsung B-Die tweaking

#### 1T

Testing is required to find a working configuration without Geardown Mode.
May require excessive voltage or CADBUS adjustment.

3333 MT/s tentatively, but needs more testing. Couldn't get 3400CL14 1T working in any
configuration. Doesn't seem worth it.

#### 4400 MT/s

Attempt to test excessively high speeds and compare to see whether it's worth the latency hit.

#### CL14

Current validated configuration after 9.5 hours memtest86:

- 3600 MT/s
- CL14-14-14-28
- tRC 42
- tRRDS 4
- tRRDL 6
- tWTRS 4
- tWTRL 12
- tFAW 16
- tRDRD_SCL 4
- tWRRD 3
- tWRWR_SCL 4
- tRTP 8
- tWR 12
- tCWL 14
- tRFC 288 (2000\*288/3600 = 160 ns)
- tRDWR 8
- 1T GDM Enabled

- ProcODT 60 Ohm
- VDDG 1000 mV
- VDDP 1050 mV
- vSOC 1.1V
- vDDR 1.45V
- RttWr Off
- RttPark RZQ/5
- Fans 100%

#### CL16

Previously validated on F32:

- 3800 MT/s
- CL16-14-14-14-28
- tRC 42
- tWR 12
- tRTP 6
- tRFC 294 (155 ns)
- tRDWR 7
- tWRRD 1
- tRDRDDD 4
- tRDRDSD 3
- tWRWRDD 5
- tWRWRSD 5
- tRDRD_SCL 3
- tWRWR_SCL 3
- 1T GDM Enabled

- ProcODT 53 Ohm
- CADBUS 40 20 24 24
- RttWr Off
- RttPark RZQ/5
- vSOC 1.112V
- vDDR 1.40V
- VDDP 1000 mV

#### Summary

Some notes

- GDM is required, 1T drops the frequency too far to be worth it.
- 3866CL16 may be worth going for
- CL14 vs CL16 is a small tradeoff that probably doesn't matter much
