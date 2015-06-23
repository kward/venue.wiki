Providing a Moveable Venue tablet client for Avid® Venue

**Author:** Kate Ward <kate.ward@forestent.com>
**Created:** 18. Apr 2015
**Updated:** 24. Jun 2015

# Background
Avid provides a VNC interface to access the Venue interface on its Profile and D-Show systems. Unfortunately, this interface is difficult to use from a tablet due to the size and number of UI elements, and lack of specific design for tablet use. This document provides a design of a middle-ware device that communicates with Venue via the existing VNC interface, and exposes an RPC (REST?) API against which clients can communicate.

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
### /version/layout/...
Supported layouts are:

- ph : Phone Horizontal
- pv : Phone Vertical (version 0)
- tv : Tablet Horizontal
- tv : Tablet Vertical

The reason for separate horizontal/vertical layouts is that multipush or multitoggle controls are referenced by X then Y based on vertical orientation. In the horizontal orientation, the control is also rotated 90°, meaning the server must compensate for the rotation.

### …/page/…
Each layout can have a set of pages.

### …/label/…
Whenever a label needs to be present, the term label should be added to the end

Labels are always string elements.

### …/ch or …/X/Y
The channel number should always come as the last element in the path. In the case of multipush or multitoggle controls, the channel will be determined by the /X/Y coordinates of the control.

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

### /input/aux/X/aux_ch/ch
There are 16 auxes, which can be setup as 8x stereo sends.

| Address           | Description              | Type  | Values              |
|-------------------|--------------------------|-------|---------------------|
| /input/aux/enable | aux enable               | bool  | false:off true:on   |
| /input/aux/level  | send level (logarithmic) | float | 0.0:-inf 1.0:+12 dB |
| /input/aux/pan    | pan (even only)          | int   | -100 .. 100         |

### /input/group/gch/ich
There are 8 groups, which can be setup as 4x stereo sends.

| Address             | Description              | Type  | Values              |
|---------------------|--------------------------|-------|---------------------|
| /input/group/enable | group enable             | bool  | false:off true:on   |
| /input/group/level  | send level (logarithmic) | float | 0.0:-inf 1.0:+12 dB |
| /input/group/pan    | pan (even only)          | int   | -100 .. 100         |

### /output
Future.

### /bank

* /bank/inputs/page : show page of inputs; 8 ch/pg; 6 pages
* /bank/outputs/page : show page of outputs; 8 aux + 4 group; 2 pages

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
