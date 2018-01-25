Welcome to the Tester wiki!

Simulation project for modeling metacommunity dynamics based on Wang and Loreau paper on **"Biodiversity and ecosystem stability across scales in metacommunities"** in _Ecology letters, Volume 19, Issue 5, May 2016, Pages 510–518._

This compilaton/execution steps below are for Linux systems. For compiling and running these codes on Windows, please follow your Windows FORTRAN compiler procedure.

To check the preliminary results, please compile the linked executable:

(a) _gfortran dvode_f90_m.f90 deterministic.f90 -o xx_ (for deterministic trajectory calculations without Euler)

(b) _gfortran det_euler.f90 -o xx_ (for deterministic trajectory calculations with Euler)

(c) _gfortran random.f90 xxxx.f90 -o xx_ (for stochastic calculations - using Euler)

(please replace gfortran with your usual compiler id, _xxxx_ by the file you would like to compile and let _xx_ be the executable name. Execution can be achieved by usual _./xx_ command on the terminal.)

Steps to simulation:

(1) Start with _deterministic.f90_. Use procedure (a) above to generate the executable. It generates system trajectories using _dvode_f90_m.f90_ in files **fort.11** and **fort.12**. It will give you a flavor of species evolution.

(2) Repeat the calculation with _det_euler.f90_ (procedure (b)). The output is in files **fort.11** and **fort.12**. Compare the results as they should be identical to those obtained from step (1). Increase the evolution time and decrease the time step _h_ if the results do not match. **If issues still persist then please report, Thanks**.

(3) (issues) Now after checking the calculations for the deterministic cases, compile the file _astoc_sim1.f90_ as per procedure (c) mentioned above and execute. The program will ask for an **input** which corresponds to the **"between patch correlation"** value. Based on the paper, pick a value in _(-0.8,0.8)_ and check the output trajectories stored in files **fort.11** and **fort.12**. Please note that the program will also print two rows as screen outputs. Here the first row corresponds to the state of the system (equilibrium in this system's case) after removing the transients and the second row corresponds to one possible state of the system after the noisy evolution. I placed these to check for numerical issues during the evolution. Corresponding lines can be removed without changing the required output.

(4) (issues) Copy _astoc_sim2.f90, random.f90_ and _exec.sh_ in a new folder, give _exec.sh_ execution permission and run the file. Data files with different biodiversity parameters for different **"between patch correlation"** values are generated, namely for _-0.8, 0.0_ and _0.8_ ...