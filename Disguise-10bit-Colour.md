## Enabling 10bit Color Edids
* In d3Manager Right click on the Project folder and open `Advanced Project Settings`
* Scroll to the bottom and on the first empty line type `enableColourFormat`
  * This will add an option under experimental to allow for setting the color format of each output
* Open up the d3 Project and go to `Feed`
* Right click on the feed window outer border 
  * Set the Colour Format to `YCbCr 4:2:2`
  * Set the EDID Emulation to `Always`
* Right click on the feed window inner border
  * Set the Timing Mode to `SMPTE`
* Apply Feed Settings

## Confirming 10bit Output
* Press `Ctrl + D` to open the Debug Window
* Under Frame Stats look at `Output BitsPerColour:`
  * This reads directly from the frame buffer to the GPU and will only report output when it geniunely being delivered

[Link to Disguise Support Article on this topic](https://support.disguise.one/s/article/How-to-check-you-are-actually-outputting-10bit)

## Testing Full vs. Limited ColourSpace in 10bit Workflows
This reporting error is due to the interpretation of the Quantisation flag within the signal itself and does not affect the colour space of the 10-bit signal.

“We are aware of an issue with limit range/full range detection but we have determined that this due to how the Displayport to HDMI adapters pass the Quantisation flag, with Native HDMI off an nVidia GPU the limited range Full range works fine and with a DP- HDMI adapter we have provided an override to account for this.  

* Download the file “10-bit FULL range - Legal_check.tif”
  * [10-bit Full Range Legal Check](https://drive.disguise.cloud/s/7de0xMOXXz5p12)  
* Copy this image into your VideoFiles directory of your d3 project for example
* Output this test pattern with your project set to 10-bit in your Feed settings
* If you can see the text “Do you see me?” within each black and white quadrant then your system is correctly receiving 10bit Full range video
* Note: provide a full-range RGB image to the GPU which then converts to YCbCr in hardware, which is the point at which the range is scaled. The chart above will let you know if the display is clamping a full-range output to limited levels but not if the machine is outputting a limited range when it should be displaying a full range

[Link to Disguise Support Article on this topic](https://support.disguise.one/s/article/How-to-test-Full-v-Limited-colourspace-in-10bit)
