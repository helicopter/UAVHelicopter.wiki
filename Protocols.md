# X-Plane 10 
See http://www.nuclearprojects.com/xplane/xplaneref.html for structure format for sending data to xplane.
Each message to send to xplane consists of a header
and multiple data input structures. Each data input structure consists of
a four byte integer index value, which matches the index of the data
to be set in the data input & output screen in xplain, and an
array of 8 four byte floating point values (i.e. float[8]) for a total size of 4+8*4 per 'message' (not including header information).
Where a 'message' is a set of data values associated with an identifier defined in xplane.
E.g. Message ID 6 is associated with the Pitch Collective message.
The ID of the various messages can be found in xplane if you
click 'Settings->Data Input & output'. The values on the far left side represents
the message ID for that message. I.e. message id 39 is the Prop Pitch message.

# SPI
SPI stands for 