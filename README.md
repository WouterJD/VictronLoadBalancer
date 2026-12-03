# VictronLoadBalancer
Victron EV Charger Load balancer (single phase)

Victron has a nice charger for Electric Vehicles; straight forward and affordable, but there is no load-balancing feature.

## Usage:

The load balancer regulates the power-consumption of the EV charger, usually during the scheduled intervals and with a maximum of 20A.

On request, the charging is started immediatly.

On request, the power is elevated to 32A (the maximum of the EV charger).

Both requests are reset at 7:00 in the morning.

## Questions/issues:

Please raise an issue with your question, problem or suggestion.

# Detailed description

## Requirements
My load balancer fulfills the following requirements:
1. The EV Charger checks the home-current to overloading the grid connection.
2. Normally, the EV is charged with 20A.
3. Normally, the EV is charged according to the planned schedule (cheap hours).
4. ChargeNow: It is possible to change to immediate loading with an external button.
5. ChargeFast: It is possible to change behaviour to 32A with an external button.

## Maximum charge current
The maximum current for the EV-charger is:
MaxCurrent = MaxGridCurrent + PV_Current - HomeCurrent

## Configuration
The load balancer works in the following environment:
1. Battery 48V
2. Multiplus II 48/5000
3. Cerbo GX; with Large OS and NodeRed activated.

The load balancer has the following **pre-requisites**:
1. There is a power-meter for HomeCurrent (in my situation the output of AC-OUT-1).
2. There is a power-meter for PV_Current (in my situation connected at AC-IN).

Modification for other configuration.
In other configurations, the PV_Current and HomeCurrent can be reprogrammed, using other controls.

## Dashboard
The Load Balancer has a dashboard, with main purpose to see visually that and how the Load Balancer works.
<img width="1891" height="662" alt="image" src="https://github.com/user-attachments/assets/46cb292a-0f72-4a5e-9ce4-4bad6abbc51b" />

## ChargeNow and ChargeFast
The dashboard provides two buttons to start charging immediaty, regardless the schedule (ChargeFast) and to charge with maximum power (ChargeFast) instead of the default of 20A. The default of 20A is chosen to reduce losses; the constant can be modified in the code.
At 7:00 in the morning, both settings are reset to the default.

The dashboard is for debugging; real buttons can be attached to the digital inputs 1 and 2.
The status of the two buttons are shown with a radio button and can be visualized with an external led (using Relay 1 and 2).
I used these buttons: https://www.amazon.nl/-/en/dp/B07RXVQ5GJ


# License

GPLv3

Copyright (c) 2020...2026 [Wouter Dubbeldam](https://github.com/WouterJD). Please have a look at the [LICENSE](LICENSE) for more details.

# Sponsor
[![Custom badge](https://github.com/WouterJD/FortiusANT/blob/master/pythoncode/sponsor36.bmp)](https://github.com/sponsors/WouterJD)

If you like to use the LoadBalancer; please leave a note on the [put yourself on the LoadBalancer map](https://github.com/WouterJD/VictronLoadBalancer/issues/2) page; thereby a sponsorship would be another great acknowledgement! Questions, problems and suggestions can be reported as an issue on github.


Of course, some dedicated cabling must be created to realize the functionality.

