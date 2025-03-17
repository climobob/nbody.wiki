### On the Solver:
* Symplectic (see [M. Gillard](https://www.mgaillard.fr/2021/07/11/euler-integration.html) ) Euler forward.
* Can change to a non-symplectic by editing point_mass.py, function step
  * Experiment: compare energy conservation for same time step. 
  * Experiment: how short does time step have to be for same energy conservation in non-symplectic
* Time step is adaptive in earth_system, proportional to r**3, where r is the minimum distance between bodies. this results in very slow integration speeds when bodies are approaching collision.
* Euler forward is not a very fast or accurate way to solve the N body problem. That's why the time step in earth_system is 10 seconds or less. It is, however, very simple to program and see what is being done.

### Some pragmatics on earth-system:
* program relies on a specified separation to be collision. The current value does not allow for Roche limit violations around the Earth, being aimed to moon-moon interactions
* In a collision, total energy is not conserved. Momentum is conserved. Point_mass.py function collision
  * Some of the orbital PE goes, in reality, to the PE of assembling the resulting body -- how much? Formula for PE of uniform density sphere
* Bodies will be pulled apart, in to small debris, at the Roche limit. The debris then rains to the larger body. Or, if they're comparable in size, both shred and the debris accumulates at the center of mass of the two bodies. In any case, it is not the simple process function 'collision' implements.
* Default run length is 4 years of 365 days. For 3 bodies without collisions that's about 8 minutes on my old desktop. Run time, without collisions or near orbits around the earth, increases quadratically with number of bodies. 6 bodies would be about 64 minutes.
* note: these are python timings. It is consistently 60-100 times faster to run computation intense codes in Fortran or C/C++

### Some pragmatics on solar_system:
* At the moment it is only Sun, Venus, Earth, Jupiter, Saturn
* With those 5 bodies, run time is about 2000 simulated years per cpu-hour
  * Experiment: Add Mercury, Mars, Uranus, and Neptune.  Do you see why I didn't include them in the first go?
  * Experiment: Add Ceres, by far the most massive asteroid. Is its effect on the earth's orbit even visible?
* At Fortran speeds, the solver could run through a 100,000 year ice age cycle in 1 hour
  * The real orbital variations require more than this, however, as the earth's tilt is important too. And it can only be represented by a real mass, not point mass.


