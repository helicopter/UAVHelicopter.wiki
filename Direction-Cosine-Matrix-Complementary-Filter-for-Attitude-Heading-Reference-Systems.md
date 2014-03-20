DCM complementary filter algorithm IMU – from http://www.starlino.com/dcm_tutorial.html

iB = {1,0,0}T, jB = {0,1,0}T, kB = {0,0,1}T
iG = {ixG, iyG, izG}^T
This is how you express i with respect to the Ground frame.  
ixG = cos(I,i) where I,i is the angle between the I and the i vectors.  So this is saying that ixG which is the i vectors projection on the X axis of the I vector. So:
cos(I,i) represents the i vectors’ projection on the global frame’s X asis (I vector).
Cos(K,j) represents the j vectors projection on the global frames Z axsis (K vector).
So the ‘Columns’ are a single vectors projections onto the global frames x, y, and z axis. 
So ‘column’ 1 of the DCM is:
Cos(I,i) = the i vector’s projection onto the global frames X axis
Cos(J,i) = the i vector’s projection onto the global frames Y axis
Cos(K,i) = the i vectors projection onto the global frames Z axis
A = {Ax, Ay, Az} represents the accelerometer output then 
K^B = -A – so this is saying if we take the global frames K axis (which points straight up) and project it onto the body frame, we would get the negative of what is coming out of the accelerometer.  
Therefore if M is the magnetometers data,
I^B = M
So J^B = KB X IB

The DCM is a 3x3 rotation matrix that consists of 3 vectors which represent the gravitational vector, the magnetometer vector, and the cross product between the two vectors. This matrix can be used to rotate a matrix from body frame, to ground frame. The matrix consists of cosines of the angles between an axis between the ground frame and body frame. 
 

(KIJ are global frame
K = gravitational vector global frame
I^B = Magnetometer vector (magnetic north)
J^B= KxI
This matrix can also be used to determine the orientation of the helicopter by taking the atan2 of various cells in the vector. 
uses accelerometer data to determine the angular velocity and takes the weighted average of that and the angular velocity provided by the gyroscope to get a change in angle. It also takes the gyro scope to determine the acceleration and weights that against the accel data coming from the accelerometers.

It doesn't drift because the DCM is fixed to an absolute position by the accelerometer and magenetometer data. and it isn't to noisy from external accelerations because the gyroscope data is used to update it. 

The resulting vectors may not be completely orthogonal. So they are corrected by taking the cross product of two vectors, then taking the cross product of the calculated vector, and one of the original vectors. That resultant vector is then averaged with the vector that wasn't taken the cross product of, and that becomes the new vector. I.e. b' = (axb)xa=b+d where d = -a(a.b) so b' = b-a(a.b)/2 and the same is repeated for the other vector so a' = a-b(a.b)/2   so the vectors are equally slightly adjusted based on the cross products to bring them 'closer' to orthoganality

DCM uses gyroscope data to measure adjustments to the DCM quickly, and then ‘settle’ on the accelerometer and magnetometer readings.

Note: I should be able to convert the ECEF data into NED using the DCM. 

The DCM representation
How the complementary filter is used to make updates to the DCM using gyroscopes, accel’s, and magnetometers
Adjusting the DCM orthogonal corrections 
Getting linear acceleration
-	Use the DCM to multiply the gravitational vector’s x,y,z axis by gravity to get what amount of x,y and z’s value is due to gravity. Then take the accelerometer reading, and subtract out this value.
-	 This works because the DCM matrix factors out linear acceleration, so you can take the I,k, J,k, and K,k values and multiply them by gravity to get what the proportional x, y, and z values are due to gravity. 
Getting euler angles
-	Get euler angles by determining the atan2 between the projection of the magnetometer on the x-y axis (cos(I,i), cos(J,i), and the projection of the accelerometer on the z, y axis (Cos(K,k) cos(J,k)). You get pitch by taking the asin of the accelerometers mapping onto the X axis. Asin gives the counter clockwise angle above the X axis (then multiply by -1).

Talk about how you avoid noise due to movement for acceleration because you are using the gyroscopes to determine orientation mostly. 

This is the matrix that is used in the equation. I should document this. 

 

http://www.starlino.com/dcm_tutorial.html
