### Basic Usage (Running SRTN, Pointing Telescope)
-	To run srtn, first cd to the directory it is located, which is srtnver3. Then, turn on the rotor controller and make sure it is in AUTO mode, signified by an A in the leftmost display window on the controller. If it is not already in AUTO mode, push the F button until you see an A. Once the controller is on, execute the command ./srtn to run the program.
-       With SRTN open and running, you may now begin to point the telescope at objects of interest and observe. In the skymap below the graphical display, you can click on any of the objects presented in it to command the telescope to point there. WHen using this method, it is important to note that you cannot just click anywhere on the skymap to point the telescope there; if you click on an empty space on the skymap, it will guide the telescope to the object closest to where you clicked. The nice thing about using the skymap, however, is that it tracks whatever object you're looking at.
-       To direct the telescope without using the skymap, click on the "azel" button on the top of the SRTN window and enter in your azimuth and elevation coordinates, separated by a space, and press enter. SRTN will not track a position if the telescope is pointed with the "azel" button.
-	Each time you use the telescope, it is wise to calibrate it within the software, which is described in the following section.
-       Before exiting SRTN, you must return the telescope to the Stow position, which you can do by pressing the "stow button" on the top of the SRTN window, or by entering 0 0 in the "azel" command.

### Making Edits
-	To modify the srt.cat file on the machine in the physics stockroom, you will need to know a little about the text editor vi. To open a file in vi, cd into the directory of the file you want to edit, and execute a command like vi srt.cat. vi initially opens in command mode, which does not allow edits. To edit the file, press i to enter insert mode. Once you are done editing your file, press esc to exit insert mode. Then, enter :w to write (save) your file, and then :q to quit out of vi.  Before you relaunch srtn, you must recompile the software by executing the command ./srtnmake. It will take a few seconds, so don’t freak out when your command line disappears for a bit. Once it does reappear, you are ready to launch srtn with your new edits.
-	The srt.cat file is the closest thing srtn has to a config file. Within srt.cat, one may change the tuning of the telescope, the system temperature, the latitude/longitude coordinates, and a host of other variables (that I do not recommend changing).
-	In srt.cat, the keyword for frequency is FREQUENCY, the keyword for lat/long coordinates is STATION, and the keyword for system temperature is TSYS. A full description of srt.cat keywords and what they're for can be found in the srt.hlp file.

### The Command Buttons of SRTN (top of the window) and What They Do
#### Clear
* As the label implies, the clear button will clear the control console display of
accumulated spectral-line data, 25-point scan data. This function is useful if the user is
accumulating multiple spectra from different sources or galactic coordinates. The system
will treat new source spectra as additions to the accumulated spectrum. (Taken from MIT SRTN user manual).

#### Stow
* Brings telescope back to stow position.

#### azel
* Refer to "Basic Usage" section above.

#### npoint
* Initiates a 25-point scan/map of the source selected. The map is 1/2 beamwidth
spaced and when finished displays a false-color, gaussian plot to the left of the
accumulated spectrum plot. (This plot will clear when the clear button is enabled). The
resulting maximum T(ant) (with associated offset) is displayed under scan results in the
information sidebar. The color plot will NOT refresh if the SRT window is reduced then
refreshed. (Taken from MIT SRTN software manual, will update with details of our version once we try it out ourselves).

#### beamsw
* Initiates a continuous "off/on/off " beamswitched comparison observation of the
selected source at the frequency settings entered with "freq". The off/on/off
measurements are a set and are complimentary, meaning that the two off-source positions
switch sign within each set. The off-source measurements are spaced at +/- 1 beamwidth
in azimuth (offset = +/- beamwidth/cos EL). "BEAMWIDTH" is set in the srt.cat file
A left mouse click on the bmsw button after the scan has started will abort the
beamswitch operation.
Results of the bmsw observation appear in the left (red) spectral plot window. (Taken from MIT SRTN software manual, will update with details of our version once we try it out ourselves).

#### freq
* Enter a frequency in MHz that you want to tune the telescope to. It will accept nearly anything, but that doesn't mean you will get good data out of observations at a frequency that isn't around 1420 MHz. 

#### offset
* Enables the user to enter any az/el offset pair desired. Left click the offset button
and enter the offsets in the command entry box. 

#### record
* Record - click on record to start and stop  
RECORD 10 SPEC in srt.cat sets interval to 10 averaging periods where SPEC
records spectrum. Without the keyword SPEC on the power is recorded. (Taken from srtn [the c version] help file).  
From MIT SRT Software manual:  
Toggles output file recording on and off. Output data files are labeled in the
form:  
 yydddhh.rad  
Record also allows the user to enter a filename.
 
#### cmdfl
* Allows you to input a command file that you've written (that has the suffix .cmd) to tell SRTN to execute a series of commands seamlessly, rather than inputting every command manually. The following are instructions from the c version of the SRTN help file.

"Command file rules:
(default filename srt.cmd)

1] reads one line at a time skipping blank lines, and lines which start with * and lines with past times

2] stops at and executes any line with current or future time
 
time format: line starts with yyyy:ddd:hh:mm:ss and is followed by cmd  
alternate format:   LST:hh:mm:ss   cmd  
current time format:   :   cmd  
current time plus n seconds format:   :n   cmd  
each line MUST start with time or :  or * for comment  

command keywords: items in [ ] are optional  
sourcename,mode,radec,azel,galactic,offset,stow,calibrate,noisecal,record,freq,roff  
sourcename (any name in catalog) [mode]  
mode n(for 25_point scan)    b(for beamswitch)  
radec hh:mm:ss  [sign]dd:mm:ss [epoch] [mode]  
azel az_deg el_deg  
galactic glat_deg glon_deg  
offset azoff_deg eloff_deg  
stow  
calibrate  
record [optional filename]  
roff (turns off record)  
freq frequency [bandwidth]num  

Note that 25_point scan runs only once while beamswitch until next cmd  
For example:  

:  Sun  
:60  
:600 Sun n  
:  stow  

goes to the sun,waits 60 seconds,does 25 point  
and after 600 seconds goes to stow.  
Note that the seconds to wait is right next to the ":"  
and otherwise there is a space before the command.  

 A command file can be checked by running in simulate mode  -see help on cmdline options
another name for a command file can be entered by clicking
on the text area."

* To run a command file other than the stock command file, write your command file in a text editor, and save it as a .txt file, NOT a .cmd file. Then go into srt.cat and on one line write "COMMAND yourcommandfile.txt" and recompile srtn with ./srtnmake. The command file will be executed automatically when you run srtn.

#### cal
* This is the button that carries out the in-software calibration. It is recommended that any SRT user do this every time they fire up the telescope.  
Basic Procedure:  
Point telescope at tree or absorber. (In our case, it will most likely be an absorber since there is an awful lot of noise from the roof wen pointing the telescope at the horizon).  
Hit the cal button and let it do its magic.  
This is nearly everything that is said in the c version of the SRTN software help file, which has been reproduced below.

Calibration - various modes are available. Enter desired mode
in srt.cat file using CALMODE keyword. Suggest CALMODE 2 or 3.
The basic method is to get the system temperature from the "Y-factor"

   Y-factor = power_on_hot_load / power_on_cold_load  
                = (tsys + hot_temperature) / (tsys + cold_temperature)

   solving   tsys = (hot_temperature - y*cold_temperature) / (y-1)

   power_on_hot_load  = with absorber over the feed  or pointing at the trees  
   power_on_cold_load = looking at cold sky  
   hot_temperature = ambient ~ 290 K  
   cold_temperature = 3 K from CMB  

Since the LNA noise temperature is very stable it is not really necessary
to get the system temperature every time you point the telescope. What is
needed is to get the power looking at an absorber or pointing at the trees fairly
frequently and the the gain of the LNA + amplifiers + dongle change with time.
CALMODE 3 is appropriate if you can point at the trees. In this case just click
on cal and the software will divide by a reference spectrum and convert the power to kelvin
assuming the power while still pointed at the trees corresponds to Tsys + Tcal. CALMODE 2 does the same by waits for the operator to hit enter when the absorber
has been placed over the feed.