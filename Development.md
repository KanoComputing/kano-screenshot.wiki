## Developing kano-screenshot

The structure of the application is quite compact. The main entry to the app is ```kano-screenshot.cpp``` which resolves all parameter parsing, obtains a bitmap of the RaspberryPI's GPU buffer, and transforms it to a png image.

The module ```xwindow.cpp``` contains all the code necessary to enumerate X11 applications and find the screen coordinates they fit on the screen.

Because the tool can only work on the RaspberryPI, the script ```kano-screenshot-tests.sh``` is a convenient way to make sure the features are working as expected.

The source directory structure contains the necessary files to create a Debian package, but you can also use ```make``` to make things easier for testing. ```make debug``` will build a binary with symbolic information so that tools like ```gdb``` can play happy alongside.
