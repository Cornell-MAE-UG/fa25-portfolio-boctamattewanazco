---
layout: project
title: "Planetary Cruise Control: Feedback Control of Stratospheric Aerosol Injection"
description: MAE 3260 System Dynamics final project modeling and controlling a simplified climate with a PI controller
technologies: [State Space Modeling, PI Control, Bode Analysis, Numerical Simulation]
image: /assets/images/mae3260-tile.png
pdf_link: /assets/MAE3260_Final_Report_Mattew_Anazco.pdf
---

*MAE 3260 System Dynamics final project. I completed every part of this project on my own: background research, the dynamic model, the simulation, and the controller design and tuning.*

## Overview

Stratospheric aerosol injection (SAI) is a climate engineering idea where sulfate aerosols are released high in the atmosphere to reflect a small part of incoming sunlight and offset warming from greenhouse gases. I picked it because it is a natural feedback control problem. The plant is slow, the actuator can only push one way, and stopping the input suddenly lets warming come back fast.

I modeled a super simplified climate with two states, global temperature anomaly and aerosol burden, estimated the parameters from published values, analyzed the open loop behavior, and designed a PI controller that holds temperature near a target while greenhouse gas forcing ramps up.

## Model

Temperature is a single thermal capacitance *C* with a restoring term *λT* (outgoing radiation linearized about a baseline climate). The aerosol burden *a* grows with the injection rate *u* and decays with time constant *τ*, and it produces a cooling forcing *ka*. Greenhouse gas forcing *d(t)* enters as a disturbance.

![Model equations, transfer functions, and block diagram]({{ "/assets/images/mae3260-model.png" | relative_url }})

**Parameters.** *C* = 7.3 W yr/(m² K) and *λ* = 1.13 W/(m² K) come from CMIP5 multi model means of a two layer energy balance fit. *τ* = 1.1 yr comes from the 12 to 14 month e folding time of stratospheric sulfate aerosol. The aerosol gain *k* = 0.28 W/(m² Tg) was the one parameter I estimated: I chose it so a 17 Tg SO₂ pulse, the size of the 1991 Pinatubo eruption, gives the roughly 0.5 K of peak cooling reported for 1992.

## Open loop behavior

Both poles are real and in the left half plane: a slow thermal pole with a 6.5 year time constant and a faster aerosol pole at 1.1 years, so the plant is stable and overdamped. A step in injection takes 20 to 25 years to settle. Cancelling 2 W/m² of forcing takes about 6.5 Tg/yr of steady injection, which is about 40% of a Pinatubo every year.

![Open loop step response and Bode plots]({{ "/assets/images/mae3260-openloop.png" | relative_url }})

## Controller design

The control law is a PI controller on temperature error, clipped at *u* ≥ 0 because injection cannot remove aerosol, with the integrator held while clipped to prevent windup. I placed the PI zero at *λ/C* to cancel the slow thermal pole, which turns the loop into a simple second order system. A damping ratio of 0.7 gives *Kₚ* = 11.0 (Tg/yr)/K and *Kᵢ* = 1.7 (Tg/yr)/(K yr). I checked stability with the full closed loop state matrix, including the integrator, and all three eigenvalues are in the left half plane.

## Results

![Closed loop simulation results]({{ "/assets/images/mae3260-results.png" | relative_url }})

* **Greenhouse gas ramp.** With no injection the anomaly reaches 1.9 K after 60 years. With the plant gain 30% lower than designed, a fixed injection schedule drifts to 0.57 K, while the PI controller stays within 0.11 K without retuning.
* **Cooling command.** A 0.5 K cooling command is followed with only 0.02 K of overshoot, settling within 5% in about 4.5 years.
* **Volcanic eruption.** A Pinatubo sized eruption cools the climate by 0.50 K under the fixed schedule. With feedback, the controller cuts injection to zero for about 3.4 years, so the dip is only 0.34 K.
* **Injection stops.** If injection stops at year 40, temperature rises about 1.2 K in ten years, roughly three times faster than with no injection at all. This is the "termination shock" problem, and it is the most important result: feedback makes SAI controllable, but it also builds up a hidden debt of warming that comes back fast if the system ever stops.

## Limits

This is a toy model: one global temperature, no deep ocean, and no regional, ozone, or rainfall effects. The controller assumes a perfect, instant temperature measurement with no noise or natural variability. The results show how feedback behaves in this simple model, not how much would really need to be injected.

## MAE 3260 concepts used

ODE modeling of a thermal capacitance and first order decay, linearization with deviation variables, state space models and eigenvalues as poles, transfer functions and block diagrams, step response and time constants, Bode plots with crossover and phase margin, PI control for command following and disturbance rejection with an actuator limit, and parameter estimation from published data.

[**Here is the complete report in PDF format.**]({{ page.pdf_link | relative_url }})
