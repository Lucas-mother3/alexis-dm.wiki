How it exactly works is with a bunch of `case` statements.

Initially, it was full of `if` and `then` statements, which bulks up the program, which was 10 kilobytes before merging the rewrite to the main branch.

It was written in shell originally, but due to errors, it was turned into a bash script. Thankfully, after the rewrite by [@Damaj301damaj-lol](https://github.com/Damaj301damaj-lol), it can run in various shells including sh.

I chose the script being written in shell because that's simpler than a C program, and it's a personal choice why it's only for TTY and not a GUI program.


The VNC part of the program works by launching the TigerVNC program and launching the specified `xstartup` file or executable, and setting it up into the designated IP address, and setting it's resolution. The user must open the VNC Viewer app from the Google Play Store.

The XSDL part of the program works by exporting both the `DISPLAY` and `PULSE_SERVER` values from user input, and the X program or a `xinitrc` file would be launched. The user must open XServer XSDL from the Google Play Store beforehand or else it wouldn't work.