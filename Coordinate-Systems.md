(Some information is from Earth Coordinates by James R. Clynch)

## Two relevant forms of coordinate systems:
* Curvilinear or Angular
* Cartesian

Think of Cartesian coordinates as being a coordinate system along an X, Y and Z axis.

Curvilinear coordinate systems are based on Latitude, Longitude, and Altitude. These coordinates represent angles between an equator and the earth's surface (which is an ellipsoid, not a perfect sphere).


The GPS sensors will provide the location of the airframe in curilinear coordinates (lat/long). However, the helicopter algorithms that I use needs to process it's location information in Cartesian coordinates. Therefore, the helicopters position information must be translated from a curvilinear coordinate system to cartesian coordinates. 


## Geodetic vs. Geocentric systems:
Geodetic/geocentric systems are a way of describing a physical point on the earth by a set of coordinates. In this case, Latitude and Longitude. 

A set of geodetic coordinates differs from geocentric coordinates because geodetic coords are determines by taking a 90 degree angle from the equator, and intersecting that with the earth's ellipsoid, and then taking a 90 degree (normal) angle where that line and the ellipsoid intersects and drawing the line back to the equator. A geocentric coordinate takes a 90 degree line at the equator, and then where that line intersects the earths ellipsoid, forms a triangle by drawing a line from that intersection point, to the center of the earth.

Latitude: -90 to 90
Longitude -180 to 180 (prime meridian = 0) positive east of the prime meridian

When the term 'latitude' is used without qualification, it means the Geodetic Latitude. 

The patterns formed by the lat and long lines are called the graticule.

http://en.wikipedia.org/wiki/Geodetic_datum

Here is a resource on converting lat/long decimal format, to degrees minutes seconds: http://geography.about.com/library/howto/htdegrees.htm
The whole number because the degrees, then take the decimal value and multiply by 60.
The whole number of that becomes the minutes, then take the decimal, and multiply by 60.
What's left is the seconds which can remain as a decimal.

Here is a link on the accuracy of lat long decimal points.
http://en.wikipedia.org/wiki/Decimal_degrees#Accuracy

## Earth Centered Earth Fixed (ECEF):
Earth centered earth fixed cartesian coordinates are represented by x,y,z coordinates where Z is point out of the north pole, X is on the prime meridian, and Y is pointing out of the indian ocean by the right hand rule. The origin of these axes is the center of the earth, at the earths center of mass (called the Barycenter).

The official geodesy system used by the DoD is the World Geodetic System 84 (WGS84). It is so finely precision-ed that models of the tectonic plate movement had to be incorporated.


## Local North East Down (NED)(from Unmanned rotor craft systems by Cai, Chen and Lee):
"The local NED coordinate system is also known as a navigation or ground coordinate system. It is a coordinate frame fixed to the earth's surface. Based on the WGS84 ellipsoid model, it's origin and axes are defined as the following:" (Page 26)
1. The origin is an arbitrary fixed point on the earth's surface
2. the X axes points north
3. The Y axes points East
4. The Z axes points down, normal to the earth's ellipsoid surface. 
Flight and navigation is carried out within this frame. In general, the takeoff point is the local NED frame origin. 
Think of it as x,y,z values, speed, acceleration, etc. are all relative to this point. Z is the altitude of how high the aircraft is from this point, how fast the aircraft is increasing in altitude is relative to how fast it is moving away from this point, etc. 


## Vehicle-Carried North-East-Down coordinate System:
Vehicle-Carried NED moves the NED frame of reference into the aircraft so that the origin is at the center of mass of the aircraft. So that the origin is at the center of gravity, X-axis points toward the ellipsoid north, y points east, and Z points down along the ellipsoid normal. In general, as the aircraft moves, the vehicle-carried NED with change relative to the local NED however, because for this project, the UAV will travel relatively slowly and will operate in an extremely small area, the Local NED will basically perfectly coincide with the vehicle carried NED. 



## Body Coordinate System:
This frame is a frame on the vehicle used to represent the orientation of the vehicle. 
It's Origin is at the center of gravity of the vehicle. X axis points out the noise of the craft. The Y axis points out the right side of the vehicle, and the Z axis points downward to comply with the right hand rule. 




## Conversion from Geodetic Lat/Long to XYZ in Local NED:
To convert from lat/long to a format that is usable by the helicopter algorithms, the system must convert from geodedic lat/long to local North East Down (NED).
In order to convert from lat/long curvilinear format, to Cartesian coordinates:
1. record the lat/long of the position of the helicopter on startup. This will act as a reference point which will be used to calculate the x,y,z positions.
2.  Using the geodedic initial coordinates, calculate the rotation matrix which will be used to go from ECEF to NED.
3. Convert the initial position to ECEF
4. After a new reading is read, convert that reading to ECEF.
5. Subtract the new ECEF reading from the initial ECEF reading to get the current relative position in ECEF
6. Multiply the current relative position by the transformation matrix calculated above.


Another good resource:
http://en.wikipedia.org/wiki/Axes_conventions#Ground_reference_frames:_ENU_and_NED
