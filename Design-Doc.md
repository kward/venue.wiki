Enabling control of Avid™ VENUE consoles using mobile devices.

**Author:** Kate Ward <kate.ward@forestent.com>  
**Created:** 18. Apr 2015  
**Updated:** 24. Jun 2015

# Background
Avid provides a VNC interface to access the Venue interface on its Profile and D-Show systems. Unfortunately, this interface is difficult to use from a tablet due to the size and number of UI elements, and lack of specific design for tablet use. This document provides a design of a middle-ware device that communicates with Venue via the existing VNC interface, and exposes an API against which clients can communicate.

# Overview
## Goals
- Communicate with Venue purely via VNC.
- Enable interaction via TouchOSC for Android and iOS devices.
- Enable interaction via a browser (e.g. Chrome) for Windows PCs.
- Provide RPC/REST API to access Avid Venue.

## Non-Goals
- Develop an application dedicated to a specific device.

## Future Ideas
- Provide a disk image for a Raspberry Pi.
- Enable band members use their phone during sound check to set their own levels.
- Store and recall initial levels per-band member.

# Design
## General
...

## Surfaces
There are several surface layouts to support, as well, different versions of the layout. These need to be incorporated in.

## OSC Addressing
The addressing scheme for UI elements will be:

`/version/layout/page/control[/mod][/num][/label]`

### /version/layout
Supported layouts for version 0 are:

- ph : Phone horizontal (not supported)
- pv : Phone vertical
- th : Tablet horizontal
- tv : Tablet vertical (not supported)

The reason for separate horizontal/vertical layouts is that multipush or multitoggle controls are referenced by X then Y based on vertical orientation. In the horizontal orientation, the control is also rotated 90°, meaning the server must compensate for the rotation.

### /page
Each layout can have a set of pages, with different types of functionality supported per page.

### /control
Each control on the page will be of a specific type, e.g. /input or /output.

### /mod
Control modifier.

### /num (also /X/Y)
A num is always a relative reference for a control. In the case of multipush or multitoggle controls, the control number will be determined by the /X/Y coordinates of the control.

Due to the need for supporting "banks" of controls, the control number does not necessarily correspond 1:1 to an actual channel number. The actual channel must be determined something like this:

    num_controls * (bank_num-1) + control_num

If there are 8 controls and 2 banks, selecting the 3rd control on the 2nd bank will equate to channel 11.

    8 * (2 - 1) + 3 = 11

### /label
Whenever a label needs to be present, the term label should be added to the end. This keeps the UI control and label as closely matched as possible.


## Specific controls

### /input/ch
As the device is simply an interface, it will not reference the physical attributes (such as input number) directly, rather all references are relative to the surface.

Each input channel supports several configuration options.

| Address           | Description               | UI Control | Type  | Values             |
|-------------------|---------------------------|------------|-------|--------------------|
| /input/level      | fader level (logarithmic) | fader      | float | 0.0:-inf 1.0:+12dB |
| /input/gain       | gain level                | encoder    | float | 10 dB .. 60 dB     |
| /input/pan        | pan position              | encoder    | int   | -100 ... 100       |
| /input/mute       | mute state                | toggle     | bool  | false:off true:on  |
| /input/solo       | solo state                | toggle     | bool  | false:off true:on  |
| /input/hpf        | hpf level                 | encoder    | int   | 20 dB .. 100 dB    |
| /input/hpf_enable | hpf enable                | toggle     | bool  | false:off true:on  |

### /input/aux/aux_num/input_num
There are 16 auxes, which can be setup as 8x stereo sends.

| Address           | Description              | Type  | Values              |
|-------------------|--------------------------|-------|---------------------|
| /input/aux/enable | aux enable               | bool  | false:off true:on   |
| /input/aux/level  | send level (logarithmic) | float | 0.0:-inf 1.0:+12 dB |
| /input/aux/pan    | pan (even only)          | int   | -100 .. 100         |

### /input/group/group_num/input_num
There are 8 groups, which can be setup as 4x stereo sends.

| Address             | Description              | Type  | Values              |
|---------------------|--------------------------|-------|---------------------|
| /input/group/enable | group enable             | bool  | false:off true:on   |
| /input/group/level  | send level (logarithmic) | float | 0.0:-inf 1.0:+12 dB |
| /input/group/pan    | pan (even only)          | int   | -100 .. 100         |

### /input/control/bank
| Address                 | Description        | Control | Type | Values            |
|-------------------------|--------------------|---------|------|-------------------|
| /input/select/bank/num  | reveal input bank  | toggle  | bool | false:off true:on |
| /output/level/bank/num  | reveal output bank | toggle  | bool | false:off true:on |
| /output/select/bank/num | reveal input bank  | toggle  | bool | false:off true:on |

### /output
Future.

## Protocol Versions
Version numbers are made with a major.minor version. Major versions indicate functional changes, and minor versions are simply layout tweaks.

### v0.0
This is the initial version, where many things will be tried, and it is expected that this version doesn’t last all that long.

**soundcheck**

This would be the main page used during soundcheck. Goals of this page are:
Expose as many input channels as possible in one bank. On the phone, this would ideally be 24, and on a tablet 48.
Expose as many output sends as possible in one bank. On the phone, this may be 6, and on a tablet 12.
For adjustments, provide ±1 dB and ±5 dB buttons.
For pan, provide a rotary encoder.

As banks will be required, provide bank buttons.

* /input/X/Y
* /output/X/Y
	* X is the channel
	* Y : 1:+5 2:+1 3:-1 4:-5

### v1.0
This version is expected to work as close as possible to the Avid S3 board.

# References
## VNC Clients
* VNC client/server C library (http://libvnc.github.io/)
* Feature complete VNC client in Go
	* client (https://github.com/mitchellh/go-vnc)
	* docs (http://godoc.org/github.com/mitchellh/go-vnc)
	* RPM (http://www.rpmfind.net/linux/RPM/mageia/4/x86_64/media/core/release/golang-mitchellh-go-vnc-0.20130606-2.mga4.x86_64.html)

## VNC Servers
* Toy VNC server (https://github.com/bradfitz/rfbgo)
* Someone’s personal project to learn VNC and Go (https://graciejs.wordpress.com/2014/04/07/a-vnc-server-in-golang-2/)
