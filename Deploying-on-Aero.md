Last available image for Aero doesn't have all dependencies to run Camera-Streaming-Daemon. In order to test it it is necessary to build the Aero image from master branch.

## Build an updated Aero image

Follow instructions on https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#get-sources in order to build and flash an Intel Aero image with last updated changes. Boot Aero board and set up an ssh connection with your computer, following information on https://github.com/intel-aero/meta-intel-aero/wiki/Functionality#wi-fi

## Copy camera-streaming-daemon to Aero board

After building camera-streaming-daemon following information on [Quickstart Guide](Quickstart-Guide), copy the binary to the board:

    $ scp camera-streaming-daemon 192.168.1.1:

## Run camera-stream-daemon

Connect to the Aero and run the daemon:

    $ ssh 192.18.1.1
    $ ./camera-streaming-daemon

## Test it

Daemon running on drone can be tested using same approaches described in https://github.com/01org/camera-streaming-daemon/wiki/Quickstart-Guide#testing page.
 
