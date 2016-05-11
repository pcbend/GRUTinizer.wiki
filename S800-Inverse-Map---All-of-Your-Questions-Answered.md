**General Notes On Inverse Map File**

The inverse map file is ordered into 4 blocks, with one file header that is only displayed once. The file header contains the Brho, the Mass and Charge of the nuclei you requested the map for, and the experiment number. After that the four blocks each have 9 columns. 
  * The first column is just a counter, and is under the heading I
  * The second column is the coefficient. 
  * The third column is the order.
  * The remaining columns are the exponents used for the respective input parameter when performing the calculation. The first exponent column corresponds to (-X position in the focal plane from CRDC1) in METERS! The second corresponds to (-AFP (dispersive angle in focal plane)) in RADIANS. The third corresponds to (Y position in the focal plane) in Meters, while the forth corresponds to BFP (non dispersive angle in the focal plane) in radians.

Each of the four blocks corresponds to the information you need to calculate one value (ata,bta,yta,dta). The correlation is:
  * Block 1 -> Calculates ATA (in units of radians)
  * Block 2 -> Calculates YTA (in units of 
  * Block 3 -> Calculates BTA (in units of radians)
  * Block 4 -> Calculates DTA (in units of 

The calculation works as follows. As an example lets assume the beginning of our map looks like this (where the dashes are not minus signs, they are just there to separate values nicely)

| I  | COEFFICIENT | ORDER | EXPONENTS |
|:------|:------|:------|:------|
|  1 | C1_1 | 1 | 1 0 - 0 0 - 0 0 |
|  2 | C2_1 | 1 | 0 1 - 0 0 - 0 0 |
|  3 | C1_2 | 2 | 2 0 - 0 0 - 0 0 |
|  4 | C2_2 | 2 | 1 1 - 0 0 - 0 0 |
|  5 | C3_2 | 2 | 0 2 - 0 0 - 0 0 |
|  6 | C4_2 | 2 | 0 0 - 2 0 - 0 0 |
|  7 | C5_2 | 2 | 0 0 - 1 1 - 0 0 |
|  8 | C6_2 | 2 | 0 0 - 0 2 - 0 0 |

If you want to perform a first order calculation you need to only use the columns in the blocks that have a "1" in the order column. The calculation would look like this:

Whatever_TA = C1_1*(-XFP)^1+C2_1*(-AFP)^1

The second order calculation would look like:

Whatever_TA = FirstOrderCalc + C1_2*(-XFP)^2 + C2_2*(-XFP)*(-AFP) + C3_2*(-AFP)^2 + C4_2*(YFP)^2 + C5_2*(YFP)*(BFP) + C6_2*(BFP)^2

And to higher order you continue in this fashion.


**Obtaining an Inverse Map File:**

The first step is obtaining a barney of the run you are interested in. The barney contains information that is needed to generate the inverse map file. The list of barneys lives [here](https://groups.nscl.msu.edu/a1900/archive/barney/list_savesets.php?dir=BeamLines/I%20Line). Follow that link, and find a barney that was created during your run of interest. 

To get an inverse map go to this [website](http://maps.nscl.msu.edu/~s800maps/). The first 4 inputs are the current (in Amps) for the 2 (quads ? and dipoles?). You can find these values in your barney file by searching "Segment 8" and they are the 4 values immediately under that heading.

The next box that need to be filled out is the magnetic rigidity. This value is taken from the top of the barney file, and is next to "Seg 8:".

Once you have this you (should) have everything you need from the barney.  You fill in the rest of the form with the pertinent information, and hit submit. The inverse map file will be sent to you within several minutes.

**Using an Inverse Map File:**

To use your new inverse map file, simply add it to your list of arguments when you open a new session of grutinizer.

**NOTE on Inverse Maps:**

You can use one inverse map file for multiple residue nuclei for the purpose of doppler shift corrections when performing analysis. You can also make a separate inverse map file for each nucleus, the choice is yours.
