# Overclocking

I sometimes obsess over efficiency and speed and things.

## Zen 3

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

WHEA very unhappy on F32 and F33j, probably F33 too

### Memory Speed/Timings

4x8GB SR Samsung B-Die tweaking

#### 3800 MT/s

Works but needs tweaking. Requires Geardown Mode Enabled.

#### 1T

Testing is required to find a working configuration without Geardown Mode.
