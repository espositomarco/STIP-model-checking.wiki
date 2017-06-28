An **intersection** is the crossing point of two perpendicular **roads**. Each road is two-way and can have one or more **lanes**. We refer to the two roads as North-South (NS) and West-East (WE).

The intersection is modeled as a **square grid**, where each **cell** corresponds to an intersection between two road lanes.

# Parameters
A generic intersection grid is modeled starting from the following parameters:
* **lanes**: number of lanes per road, including both directions

Thus, each intersection has lanes^2 cells.

For easiness of modeling, we introduce two commodity variables:
* cells, the number of cells;
* dlanes, the number of lanes in each direction (equal to lanes/2).