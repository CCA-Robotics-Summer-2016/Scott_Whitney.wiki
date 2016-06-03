Welcome to the Scott_Whitney wiki!

Motor: does not want to turn as desired when hooked up to one motor. Going to try and reconnect the H-bridge set up.

First, I checked the battery and it turned out the 9v snap was not connecting correctly to the battery and was replaced.

Afterwards the motor ran properly hooked up to the Arduino and the H-bridge with the single motor program.

When running double motors the newly added motor would not run correctly with the first, failing entirely to turn on.

both motors now run correctly after placing the motor into the correct spot. However they turn in opposite directions so I will now switch the polarity.

Both motors although running are not reacting to the program neither wanting to stop. However, the left one turns on and off again.

Redid the wiring for the motors and now one is turning off and on - back and forth correctly while the other one lies dormant.

Discovered a problem in the code where I had neglected to put in pinMode OUTPUT under void setup for the new motors pins.

They now both turn together successfully. 