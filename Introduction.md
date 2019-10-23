## The tool

Kano Screenshot is a console tool that allows you to take *png* screenshots of virtually any application running on the RaspberryPI. Because the Raspberry's Graphical Processing Unit provides multiple layers to access the display, most popular Linux screenshot applications available do not always work.

Programs that take advantage of the PI's OpenGL ES drawing capabilities like Minecraft, OMXPlayer, XBMC will all be captured by kano-screenshot.

## How to install it

### Kano OS

*kano-screenshot* is installed by default in Kano OS.
Package name: `kano-screenshot`
Binaries:

* `/usr/bin/kano-screenshot`
* `/usr/share/doc/kano-screenshot/kano-screenshot-tests.sh`  

```kano-screenshot-tests.sh``` allows you to test the various features on your RaspberryPI. Make sure you execute it from an isolated directory with read/write permissions.

### Other environments

If you want to use kano-screenshot on different operating systems like Raspbian, you need to install the development tools ```build-essential```, RaspberryPI firmware development files ```libraspberrypi-dev```, and x11 development library ```libx11-dev```. You can always invoke ```debuild``` which will resolve all build depencies for you.

`sudo apt install build-essential libraspberrypi-dev libx11-dev`

Run ```make``` in the top folder. If successful, the compiled files should now be in your ```src``` folder as ```kano-screenshot``` and ```kano-screencapture```

It is also possible to build on an i686 Linux system using an ARM root jail.

## How it works

The easiest use is to simply invoke the tool without further options. It will give you a png image file straight away on your current directory. There are more useful features like cropping an area off the screen, resizing the image, and capture the area occupied by an X11 application window.

Calling ```kano-screenshot -?``` will give you a summary of all available options.

The resolution of the display can be configured from this setting. The list of modes offered depend directly on the screen/monitor used.
