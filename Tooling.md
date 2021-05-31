Each point on earth maps to a point in the celestial sphere. Longitude maps to right ascension (measured in hours, 0 to 24) and latitude maps to declination (measured in degrees from -90 to 90). Star Sandwich obtains the observer’s nadir/zenith and then queries MongoDB to grab stars in a given range. So e.g. if the declination of the zenith is -60 degrees and the right ascension is 21.234, it would query between -58 and -62 for declination, and 21.0 and 21.4 for right ascension.

The goal is to make that range as small as possible, and still ensure that every point on earth would have a star from my database fall in that little rectangle that is being searched. An executive decision was made to get the ranges small enough such that _most_ points on earth have a star from the database. As it stands, Santa Claus wouldn't enjoy this app much since the current ranges have a lot of points on the North pole that won't have any stars.

## Generalized Problem
There exists a set of points in 2D space. The units are in hours on the x-axis and degrees on the y-axis. The range of values for the x-axis are -90 to 90, and 0 to 24 on the y-axis. Dividing up this grid into equal size rectangles, what is the smallest size the rectangles can be such that each one has at least one point in it?

## Python Implementation
The entire celestial sky is divided into rectangles. So for example if the range is ± 2.5 degrees declination, then coordinate 0 would encompass the declination points from 0 to 2.49999999999 (in reality that is going to be -90.0 to -87.499999999999999 since declination starts at -90, but 0 is a nicer number to describe). The same process is done for right ascension.

The script loops through each point in the database. From each point, it is determined what rectangles will contain this point. The point is added into a 3D array. Right ascension for the x, declination for the y, and the "z" is a list containing lists of stars. The picture below hopefully explains the rationale.

![Picture1](https://user-images.githubusercontent.com/36081235/120225624-90890c80-c213-11eb-87fb-5eca053abe98.jpg)

You can imagine those dotted vertical lines as the range that my query will be looking for. So the effective range is that oval that connects the lines. Thus one single star should always encompass 6 different rectangles in the sky (note for edge cases the rectangle is just thrown out out if its out of bounds for the values for either right ascension or declination).

Once every point has been processed, the 3D array is looped through and if a point on the grid has an empty list, that means that section in the sky does not have any stars from my database.

It's a little hard to verify this algorithm since there are over 100,000 stars in the database. Nevertheless, a couple of instances were tested where there weren't any stars in a given sky range and sure enough when the database was queried with values in that range, no star was found.

There is strange behavior where sometimes increasing one of the ranges actually results in _more_ rectangles without stars. Example, 2.5 range for declination and .25 range for right ascension with this algorithm shows 100% coverage. But if the declination range is changed to 2.51254, then now there is one rectangle that doesn’t have any stars. One hypothesis could be that some stars could just barely be in one of the rectangles. By slightly increasing the size of the range of one of the rectangle sides, that point is now inside of a new one and the old one no longer has any stars in it. The below picture illustrates said hypothesis.

![rect1366](https://user-images.githubusercontent.com/36081235/120227067-80266100-c216-11eb-8083-a63faac25810.png)
