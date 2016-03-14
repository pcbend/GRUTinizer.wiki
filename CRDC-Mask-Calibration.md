A pdf of the drawing of the crdc masks can be viewed [here](https://groups.nscl.msu.edu/s800/Users/How-to/mask.pdf)

**NOTE**-> The GValue "names" that we are using (currently) for mask calibrations are called 
  * CRDC1_Y_SLOPE
  * CRDC1_Y_OFFSET

The slope and offset the CRDC_X values are always the same:
  * CRDC#_X_SLOPE = 2.54
  * CRDC#_X_OFFSET = -281.94

To get the Y values you must use the known values from the map pdf above and correlate them to the values you see in your map run file.

Notable points on the map pdf:
##Table Title
| Hole Number | Local Position | Centered Position | 
|:------|:------|
