An **intersection** is the crossing point of two perpendicular **roads**. Each road is two-way and can have one or more **lanes**. We refer to the two roads as North-South (NS) and West-East (WE).

The intersection is modeled as a **square grid**, where each **cell** corresponds to an intersection between two road lanes.

# Parameters and Variables
A generic intersection grid is modeled starting from the following parameters:
* **lanes**: number of lanes per road, including both directions

Thus, each intersection has lanes^2 cells.

For easiness of modeling, we introduce two commodity variables:
* **cells**, the number of cells;
* **dlanes**, the number of lanes in each direction (equal to lanes/2).


# Lanes
The lanes are numbered from 0 to _dlanes_, starting from the innermost to the outermost.

# Cells
The cells are numbered from 0 to _cells_, starting from the cell at the North-West vertex and increasing towards East.

# Trajectories
A **trajectory** is the sequence of cells that a vehicle goes through while crossing the intersection.
We define the following rules for crossing, according to the lane number.
0. The lane number of a vehicle always stays the same.
1. A vehicle in lane 0 can go straight or turn right.
2. A vehicle in a lane between 1 and dlanes-1 can only go straight.
3. A vehicle in lane dlanes-1 can go straight or turn left.
4. Each trajectory can include at most one direction change.

We now list the tajectories relative of each possible way of crossing a generic intersection.
In general and when not trivial, we call **e** the first cell in the trajectory and **k** the cell where the vehicle changes its direction.

## Straight Crossings
1. **W->E**: e, e+1, ... , e + (lanes -1)
2. **E->W**: e, e-1, ... , e - (lanes -1)
3. **N->S**: e, e +lanes, e +2 * lanes, e + (lanes-1) * lanes
4. **S->N**: e, e -lanes, e -2 * lanes, e - (lanes-1) * lanes

## Right Turns (one-cell trajectories)
1. **S->E**: cells-1
2. **N->W**: 0
3. **W->S**: cells-lanes
4. **E->N**: lanes-1

## Left Turns
1. **W->N**: cells/2, cells/2 + 1, ... , cells/2 + dlanes (=k), k - lanes, k- 2 * lanes, ... , k - dlanes * lanes
2. **S->W**: cells - dlanes (=e), e - lanes, e - 2 * lanes, e - (dlanes * lanes) (=k), k -1, k-2, k - dlanes
3. **E->S**: dlanes * lanes -1 (=e), e - 1, e - 2, e - dlanes (=k), k + lanes, k + 2 * lanes, k+dlanes * lanes
4. **N->E**: dlanes - 1 (=e), e + 1 * lanes, e + 2 * lanes, ... , e + dlanes * lanes (=k), k+1, k+2, ... , k + dlanes
