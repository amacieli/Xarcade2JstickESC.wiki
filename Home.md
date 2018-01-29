Welcome to the Xarcade2JstickESC wiki!

## What is this
This repository builds on the excellent Xarcade2Jstick program (for Linux/Ubuntu), and makes sure that the SELECT + START keys, when pressed together, exit MAME by simulating an ESC key press.  This has been hard-coded into the program for both Player 1 and Player 2.

So, if:
"1" and "3" are pressed at the same time, the "ESC" key is simulated.
...and, if...
"2" and "4" are pressed at the same time, the "ESC" key is simulated.

Therefore, if all you want to do is have a way to get out of MAME games with only your X-Arcade joysticks, you can, and without using any additional macro programs (that very often fail to compile properly, and that I found particularly annoying).

## Why did I build this
Two reasons:
1. At time of writing (Jan 28, 2018), the original [Xarcade2Jstick](https://github.com/petrockblog/Xarcade2Jstick) program did not seem to run as documented, leaving no way to exit MAME games.  Only Player 2 was configured to do something if "2" and "4" were pressed at the same time, and that combination only entered the MAME menu.  I wanted to avoid this altogether, and give both players a way to exit the game if they liked.
2. I wanted to avoid the use of separate macro programs just to exit MAME.  At the same time, I wanted to re-use as much of the RetroPie project as possible, allowing me to use my X-Arcade joystick not just for MAME*, but for other emulators as well.

** RetroPie does not use the latest version of MAME, as it targets the Raspberry Pi.  There are two drawbacks with the Raspberry Pi that I found unacceptable:
a. While RetroPie works very well when running on the Pi, I noticed that some MAME games did not play well, and dropped their frame rates considerably (e.g., R-Type LEO).  Therefore, I built an Ubuntu-based rig, running on a more-powerful microATX motherboard and AMD processor.
b. Some of the games I wanted to play wouldn't work due to the age of the emulators involved.

## To install Xarcade2JstickESC
First, go to your home directory

`cd ~`

Then get the source code for this program:

`git clone https://github.com/amacieli/Xarcade2JstickESC`

Now, change directory:

`cd Xarcade2JstickESC`

And build/compile the program:

`make`

Now the program has to be installed:

`sudo make install`

and then

`sudo make installservice`

## To uninstall Xarcade2JstickESC
When in the Xarcade2JstickESC folder,

`sudo make uninstallservice`

and then

`sudo make uninstall`

## Technical stuff
You can make similar modifications yourself.  The only file that I think you need to adjust is `main.c` in the `src` folder.

The code that runs when "1" is pressed is:

```
case KEY_1:
    if (keyStates[KEY_3] && xarcdev.ev[ctr].value) {
        uinput_kbd_write(&uinp_kbd, KEY_ESC, 1, EV_KEY);
        uinput_kbd_sleep();
        uinput_kbd_write(&uinp_kbd, KEY_ESC, 0, EV_KEY);
        combo = 2;
        continue;
        }
    /* it's a key down, ignore */
    if (xarcdev.ev[ctr].value)
        continue;
    if (!combo) {
        uinput_gpad_write(&uinp_gpads[1], BTN_START, 1, EV_KEY);
        uinput_gpad_sleep();
        uinput_gpad_write(&uinp_gpads[1], BTN_START, 0, EV_KEY);
        } else
        combo--;
    break;```
