**I KNOW THIS PROBABLY DOESNT BELONG HERE BECAUSE THIS IS ANALYSIS RELATED, AND NOT REALLY ASSOCIATED WITH THE SOFTWARE, BUT I WANT TO REMEMBER SO HERE IT IS **

These are sort of running notes that I (JAB) am making on stuff that needs to be done before you can get to "physics" analysis.

1. Gate on incoming beam using OBJ vs XFP timing.
2. CRDC Stuff:
   * Look at pad amplitudes (I dont know how yet, data vs sample??) and should be a flat line.
   * Perform mask calibration. I will not outline this here.
   * Make y drift correction. To do this (I think) plot Non Dispersive Y value (1d histogram). This value should be centered on 0. You want to make sure that the y is aligned for **ALL** runs. You can set this value in your GValue using the "name" CRDC1_GLOB_Y_OFF
   * Shift ATA and BTA values so they are centered on zero. Use the GValues "named" ATA_SHIFT etc.