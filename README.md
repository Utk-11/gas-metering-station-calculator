# Gas Metering Station Calculator

An Excel model of the calculations behind a natural gas metering station. You give it the gas composition from a gas chromatograph and the 4–20 mA signals from the meter's transmitters, and it works out how much gas flowed and how much energy that gas carried.

I'm a final-year electronics engineering student, and I made this while preparing for instrumentation roles in the oil and gas sector. I wanted to see how a pipeline actually measures and bills gas, so I worked through the whole chain in a spreadsheet, from raw transmitter signals to MMBTU.

![Gas quality tab](screenshot-gas-quality.png)

## What's in the workbook

There are three tabs:

**Gas quality** takes a gas analysis in mol % and calculates the gross calorific value, relative density and Wobbe index. It follows ISO 6976:1995 (published in India as IS 14504:1998), including the real-gas correction.

**Flow and energy** takes one day of hourly readings from the three transmitters on an orifice meter (differential pressure, line pressure and temperature) and turns them into flow in standard m³ and energy in MMBTU. It also checks every signal for faults and raises high and low pressure alarms.

**How it works** lists every step and formula with live example values, so you can follow the numbers through.

## The calculations

**Gas quality**

| Step | Formula |
|---|---|
| Molar mass of the mixture | M = Σ xᵢ·Mᵢ |
| Gross calorific value (ideal gas) | H = Σ xᵢ·Hᵢ, where each Hᵢ = molar heating value ÷ 23.645 m³/kmol |
| Compression factor | Z = 1 − (Σ xᵢ·√bᵢ)² |
| Gross calorific value (real gas) | H_real = H ÷ Z |
| Relative density | d = (M ÷ M_air) × Z_air ÷ Z |
| Wobbe index | W = H_real ÷ √d |

**Flow and energy**

| Step | Formula |
|---|---|
| Signal to value | value = (mA − 4) ÷ 16 × range |
| Signal check (NAMUR NE 43) | fault at 3.6 mA or below, or 21 mA or above; flagged outside 3.8–20.5 mA |
| Gas density in the pipe | ρ = p·M ÷ (Z·R·T) |
| Orifice mass flow | q = C ÷ √(1 − β⁴) × ε × (π/4)·d² × √(2·ΔP·ρ) |
| Standard volume | SCM/h = q ÷ ρ_ref × 3600 |
| Energy | MMBTU/h = SCM/h × H_real ÷ 1055.056 |

When a transmitter fails, that hour is left out and filled with the day's average flow, similar to how a flow computer uses a substitute value.

## Results with the sample data

Two example gases, one leaner and one richer in ethane and propane:

| | Gas A (leaner) | Gas B (richer) |
|---|---|---|
| Gross calorific value | 38.97 MJ/m³ (9,308 kcal/SCM) | 41.86 MJ/m³ (9,998 kcal/SCM) |
| Relative density | 0.607 | 0.630 |
| Wobbe index | 50.01 MJ/m³ | 52.74 MJ/m³ |

Gas B carries 7.4% more energy in every cubic metre. That's basically why gas is sold by energy and not by volume.

For the flow side I ran one simulated day and broke a few things on purpose to check that the sheet would catch them:

| Hour | What I changed | What the sheet did |
|---|---|---|
| 9 | Temperature signal pushed over range (20.7 mA) | Flagged the hour as CHECK |
| 14 | DP transmitter "wire break" (2.0 mA) | FAULT: hour left out and filled with the day's average |
| 20 | Line pressure dropped to about 9 bar(g) | LOW PRESSURE alarm |
| 22 | Line pressure raised to 52.5 bar(g) | HIGH PRESSURE alarm |

All four were caught. The day's total came to 0.917 million standard m³, or about 33,865 MMBTU.

Something interesting happens if you switch the pipeline to Gas B: the day's volume drops by about 2%, but the energy goes up by about 5%. A heavier gas gives less volume for the same pressure drop, but each cubic metre carries more energy.

![Flow and energy tab](screenshot-flow-and-energy.png)

## How to use it

Download `Gas_Metering_Station_Calculator.xlsx` and open it in Excel or Google Sheets. Change any yellow cell (the gas composition, which gas is in the pipeline, or the hourly mA readings) and everything else recalculates.

## What I simplified

- Only six components (methane, ethane, propane, n-butane, nitrogen and CO₂), and the gas is treated as dry.
- The orifice discharge coefficient is fixed at 0.605 and the expansibility factor at 1. ISO 5167-2 calculates both properly.
- The compression factor inside the pipe is fixed at 0.92. A real flow computer calculates it from the composition (AGA-8, for example).
- All the readings and compositions are made up for testing. None of it is real pipeline data.

## What I'd add next

- The ISO 5167 discharge coefficient calculated from the Reynolds number
- A calculated compression factor instead of a fixed one
- More components (iso-butane, pentanes and heavier) and an uncertainty estimate

## References

- IS 14504:1998 (identical to ISO 6976:1995), *Natural gas: calculation of calorific values, density, relative density and Wobbe index from composition*. [Free copy](https://law.resource.org/pub/in/bis/S11/is.14504.1998.pdf)
- [ISO 6976:2016](https://www.iso.org/standard/55842.html), the current edition
- NAMUR NE 43, for the 4–20 mA failure signal levels
