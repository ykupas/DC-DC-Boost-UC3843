# DC-DC-Boost-UC3843
DC to DC boost converter, output variable voltage, with current mode control using PWM controller UC3843.

Vin = 12V
Variable Vout = 12V ~ 32V
Max Pout = 60W
Current Limitarion = 0.03A ~ 2A

All calculations are specified at calculations.sm file, taking the worst-case scenario into account (30V and 2A) for compensation type II circuit.

## Simulation

Plant simulation with open loop. 

![plant-simulation](img/plant-results.png)

UC3843 control simulation with different load transients.

![sim-results](img/sim-results.png)

Change Rfbadj (10kR potentiometer) to change the output voltage. Step parameter simulation results (with highest output current).

![step-Rfbadj-results](img/step-Rfbadj-results.png)

Change Rcsadj (2kR potentiometer in parallel with 1.5kR) to change the max output current. Step parameter simulation results (with highest output voltage).

![step-Rcsadj-results](img/step-Rcsadj-results.png)