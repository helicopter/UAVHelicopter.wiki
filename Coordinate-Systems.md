(Some information is from Earth Coordinates by James R. Clynch)

Two forms of coordinate systems:
* Curvilinear or Angular
* Cartesian

Think of Cartesian coordinates as being a coordinate system along an X, Y and Z axis.

Curvilinear coordinate systems are based on Latitude, Longitude, and Altitude. These coordinates represent angles between an equator and the earth's surface (which is an ellipsoid, not a perfect sphere).


The GPS sensors will provide the location of the airframe in curilinear coordinates (lat/long). However, the helicopter algorithms that I use needs to process it's location information in Cartesian coordinates. Therefore, the helicopters position information must be translated from a curvilinear coordinate system to cartesian coordinates. 


Geodetic vs. Geocentric systems:
Geodetic/geocentric systems are a way of describing a physical point on the earth by a set of coordinates. In this case, Latitude and Longitude. 

A set of geodetic coordinates differs from geocentric coordinates because geodetic coords are determines by taking a 90 degree angle from the equator, and intersecting that with the earth's ellipsoid, and then taking a 90 degree (normal) angle where that line and the ellipsoid intersects and drawing the line back to the equator. A geocentric coordinate takes a 90 degree line at the equator, and then where that line intersects the earths ellipsoid, forms a triangle by drawing a line from that intersection point, to the center of the earth.

http://en.wikipedia.org/wiki/Geodetic_datum


define ecef and other coord systems


define process for going from geodetic lat/long to body frame.