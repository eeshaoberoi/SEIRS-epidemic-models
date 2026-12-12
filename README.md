There are 5 files enclosed in this github repository - 
The first file is the SEIRS equation model, where SEIRS delay differential equations have been used to describe the spread of the disease. 
There are also some SEIRS and SIRS lattice models with a time delay introduced, where the cell only goes from R->S after a certain time period has elapsed
Everything has been heavily commented, to explain specific lines of code. 
//
1. SEIRS equation model - time delay -> Simple SEIRS equations have been used, with a time delay introduced. There is a time delay (tau) introduced when individuals go from the R->S phase. Based on how you toggle this, you can increase/decrease the time taken to lose immunity. 
//
    dS = -beta * S * I / N + delta * R_delayed
    dE = beta * S * I / N - sigma * E
    dI = sigma * E - gamma * I
    dR = gamma * I - delta * R_delayed
//
2. SEIRS Full sweep model -> In the SEIRS full sweep model, in every sweep, every single cell in the simulation updates with decided probabilities simultaneously. If the cell beside a susceptible cell is infected, the cell then becomes exposed with probability beta, and then infected with probability sigma, recovered with probability gamma, and then becomes susceptible again with probability delta.
The code is heavily commented.
//
3. SEIRS lattice model - Time delay -> For this model, only one cell in the simulation updates in each loop. This is Aman's code. The probabilities are the same as those in the full sweep model.

4. SIRS Full sweep and lattice models work exactly the same as the corresponding SEIRS models, they are just prototypes without the E (Exposed) compartment introduced. 
