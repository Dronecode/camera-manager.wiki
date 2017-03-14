# Quickstart Guide

## Install Pre-Requisites
In order to compile you need the following packages:

 - GCC compiler
 - C and C++ standard libraries
 - GLib 2 (https://wiki.gnome.org/Projects/GLib)
 - Avahi 0.6 or newer (https://github.com/lathiat/avahi)
 - GStreamer 1.10 or newer (https://gstreamer.freedesktop.org/)

## Build

Build system follows the usual configure/build/install cycle. Configuration is needed to be done only once. A typical configuration is shown below:

    $ ./autogen.sh && ./configure CFLAGS='-g -O2' \
        --sysconfdir=/etc --localstatedir=/var --libdir=/usr/lib64 \
        --prefix=/usr
Build:

    $ make

Install:

    $ make install
    $ # or... to another root directory:
    $ make DESTDIR=/tmp/root/dir install

## Running

Camera streaming daemon is composed of a single binary that can be run without any aditional parameter:

    $ camera-streaming-daemon