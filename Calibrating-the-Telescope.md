#### Hardware Calibration Instructions

-	If you have built a new component for the telescope, or if it hasn’t been calibrated in a while, you’ll want to give it a tune-up. The idea is to calculate what the telescope’s system temperature is and correct for the noise that comes with that temperature.
-	First, make sure the telescope is tuned to the H1 line, 1420.406 MHz.
-	Then, you need to measure the power output of the system when the telescope is pointed at a bush/tree/absorber that you know the temperature of (assumed to usually be around 290 K).
-	To measure the power output, get out the spectrum analyzer and attach a male SMA to male BNC cable to it. Open up the dongle interface box and attach the BNC end of the cable to the cable that feeds into the dongle (you will need to remove the adapter that allows the cable to be plugged into the dongle). 
-	Turn on the spectrum analyzer and press “2” to set it to scan the 1-2 GHz range. As the spectrum analyzer is scanning, you will see little bars pop up in the 1400 MHz range. The big number towards the top of the screen is the signal strength, measured in dBm (decibel-milliwatts). Record the value of this number when the telescope is pointed at your absorber/tree and when it is pointed at the empty sky.
-	Convert your data from dBm to watts (you can find a converter on the internet).
-	Now you must calculate the y-factor, which is just the ratio between the power on a hot load (absorber/tree) and the power on a cold load (empty sky).    y = PH/PL , where PH  is power on a hot load, and PL is power on a cold load.
-	Once you have gotten a y-factor (which should be a number greater than 1), you can then calculate Tsys : Tsys = (TH – TLy)/(y – 1), where TH is the temperature of your absorber/tree (usually assumed to be around 290 K), and TL is the temperature of empty sky, assumed to be 3K.
-	Once you have calculated your new Tsys ,, change the TSYS variable in srt.cat to your new value.

#### Software (within SRTN) Calibration Instructions
