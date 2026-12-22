# Assembly and Software

This will likely take several hours, largely devoted to assembling the physical robot which arrives in kit form.

### Hiwonder Qtruck

Start by assembling the Qtruck robot, following the instructions for the default "transfer" model. To help the vision system with white floors, use a black Sharpie to __outline__ the heart-shaped plate holding the gripper servo. Also, skip the black __spiral wrap__ around the servo wires since this can block the camera view. To further clear the view, route the gripper servo wire across the back of the hand then up from underneath the wrist.

![Gripper details](gripper_marked2.jpg)

As a general rule you should not grab or lift the robot by its arm, as tempting as this might be. Over time this stresses the bearing of the rotation servo and the arm gets __wobbly__. I had to replace the servo because of this! Instead, grab the robot by the front of the circuitboard, as shown below.

![Where to lift](lift_points.jpg)

### Software Environment

Start by __copying__ the whole GitHub [project](../project) directory somewhere on your machine (e.g. "Baijiu"). You also need to download and install [Python](https://www.python.org/downloads/windows/) if you do not already have it. Finally, install the additional needed infrastructure by opening a command line and typing:

    py -m pip install kaspersmicrobit keyboard

The Qtruck robot also needs to have software installed that establishes a Bluetooth link with the laptop. To do this, connect the robot to your computer using the mini-USB at the rear of the small Microbit board on top. You should see a drive window pop up with just a few files in it. Drag and drop __qt_blulink.hex__ onto this window to start the programming process. When it is finished, the drive window should re-appear (but there will be no trace of the hex file). 

On the first run, the robot will calibrate its onboard __magnetic compass__. As suggested by the scrolling message, rotate the robot through all 3 axes until the 25 lights on the back are all on. After this you should see a big red "X" which means the robot is waiting for a connection. You only have to do the calibration once but, if you want to force it to run again, hold down the left "B" button while powering-on to enter this mode.

    py pc_drive.py

You can test out the basic Bluetooth functionality by invoking the command above. This program uses simple keystrokes to drive the robot's actuators and LEDs, and shows you the state of the simple sensors available. It also reports the robot's __ID__ upon connection.

### Configuration File

The main programs will work somewhat better if the robot has a proper configuration file. Otherwise you may notice the complaint: "Could not read file: config/xxxxx_calib.cfg !" Each Microbit controller has a unique 5 character ID which is reflected in the xxxxx. Once you know the ID of your board (e.g. from running pc_drive, above), rename the file [robot_calib.cfg](../project/config/robot_calib.cfg) to match (e.g. "tagig_calib.cfg"). The first line inside this file is the __robot's name__. You can change it to whatever you want. The second line is the streaming camera's URL (usually 192.169.0.50). The third line has the zero degree offsets for the 3 arm servos (see below). The fourth line lists the pan, tilt, and roll offsets for the camera (via utility at end of [Camera](camera.md) section). 

To get proper values for the __servo offsets__ on the third line, start by double clicking on the [remote.bat](../project/remote.bat) file. Using the PgUp and PgDn keys (while holding down "Alt" for finer positioning) adjust the spacing between the fingers until they just touch. Next, use the up and down arrow keys (with Alt) to move the grasp point between the fingertips exactly 43 mm off the floor. Finally, use the left and right arrow keys (with Alt) to align the grasp point with the robot's direction of travel. Once these steps have been accomplished, add the three numbers in the status line "... servo[ -2 0 12] ..." to the values in the third line of the configuration file.

---

October 2026 - Jonathan Connell - jconnell@alum.mit.edu