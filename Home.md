This wiki describes the model used in the formal verification of the AP-IP protocol described in the article [...]

* I is a set of [intersections](https://github.com/espositomarco/STIP-model-checking/wiki/Intersection-Model), each one identified with an integer number from 0 to i (i >= 1).
* A **road segment** is the part of a road which leads to or leaves an intersection. It is identified by two values:
1. __i__, the identifier of the intersection,
2. __C__, the cardinal point (N, S, E or W).

# Ticks
According to the paper, vehicles exchange messages at with a frequency of 10Hz, so we use 1/10th of a second as tick value.

# Speed 
In order to obtain a plausible movement of the vehicles, we assume:
* A cell is 6 meters long
* The maximum speed is 15 m/s

Thus, at the maximum speed, a vehicle goes through a cell in 4 ticks (0.4 seconds).

We model a vehicle's possible speed values as an array of integers **S** [4, 5, 6, 7, 8, 9, 10, 14, 20, 40, -1] and its current speed as an integer s between 0 and 11. If s is -1, the vehicle does not move. If s is any other value, the speed would be 6/(S[s]/10).

To each vehicle is associated a real variable **t**, which represents the progress made in travelling through the cell. At each tick, if the vehicle travels at speed s, t is increased by 1/s. When t reaches or exceeds 1, the vehicle moves to the next cell and t is updated to t - 1.0.

# Acceleration (and Deceleration)
Each vehicle has an acceleration parameter **av** and a deceleration parameter **dv**.
If the vehicle accelerates, its speed index s is increased by av, while if it decelerates, s is decreased by **dv**.

# Distance from intersection
Given two constants **d_enter** and **d_exit**, a vehicle that is approaching to an intersection has distance **d** (real) to it. At each step, d is decreased by 6/S[s] * 1/10. When d reaches 0, the vehicle has arrived to the intersection.