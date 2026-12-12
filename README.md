There are 5 files enclosed in this github repository - 
The first file is the SEIRS equation model, where SEIRS delay differential equations have been used to describe the spread of the disease. 
There are also some SEIRS and SIRS lattice models with a time delay introduced, where the cell only goes from R->S after a certain time period has elapsed
Everything has been heavily commented, to explain specific lines of code. 

SEIRS equation model - time delay -> Simple SEIRS equations have been used, with a time delay introduced. There is a time delay (tau) introduced when individuals go from the R->S phase. Based on how you toggle this, you can increase/decrease the time taken to lose immunity. 
dS/dt=-\frac{\beta SI}{N}+\xi R\)
dE/dt=\frac{\beta SI}{N}-\sigma E\)
dI/dt=\sigma E-\gamma I\)
dR/dt=\gamma I-\xi R\)
