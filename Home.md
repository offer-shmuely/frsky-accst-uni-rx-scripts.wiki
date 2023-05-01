# UNI install steps

### Here are the basic steps for UNI install:
1. Download the correct files for your receiver ([frsky-accst-uni-rx-firmware](https://github.com/offer-shmuely/frsky-accst-uni-rx-firmware) ).
2. Install them like a normal FrSky firmware update. (whatever method you prefer.)
3. Bind the receiver to the transmitter. (You will not have any control over servos until the receiver is activated, see next steps.)
4. Download, install and then run the [UNI-Activate.lua](https://github.com/offer-shmuely/frsky-accst-uni-rx-scripts/blob/main/edgeTx/SCRIPTS/TOOLS/UNI-Activate.lua) program on your transmitter (their are versions for Ethos/OpenTX/ERSkyTX). This program will talk with the receiver and generate a code specific to that receiver.
5. Email to code to [contact@alofthobbies.com](mailto:contact@alofthobbies.com) and we will send you another code that you enter into the activation program. 
6. Enter that code, and your receiver is now ready to be used.
run again the [UNI-Activate.lua](https://github.com/offer-shmuely/frsky-accst-uni-rx-scripts/blob/main/edgeTx/SCRIPTS/TOOLS/UNI-Activate.lua) - enter the code into the LUA script
7. your RX is now activated

Notes:
* There is a Stats app ([UNI-Statistics.lua](https://github.com/offer-shmuely/frsky-accst-uni-rx-scripts/blob/main/edgeTx/SCRIPTS/TOOLS/UNI-Statistics.lua)) you can run on your transmitter if you want to geek out on some of the fine details, but this is not needed for normal uses.
* You need to do this process for each Rx separately - each Rx has a different Activation code and needs it's own Activation key

Thanks, Wayne!

