<img src="docs/images/icon.png" alt="" width="96" align="left">

# TS-990S Desktop Front Panel

**Control your Kenwood TS-990S from your Windows PC or Mac, with both
receivers, the bandscope, a logbook, a DX cluster, FT8, CW, RTTY, PSK31 and
FreeDV built in.**

[![Download](https://img.shields.io/github/v/release/lmacc/Kenwood-TS-990-Releases?label=Download)](https://github.com/lmacc/Kenwood-TS-990-Releases/releases/latest)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?logo=windows)
![macOS 13 and later](https://img.shields.io/badge/macOS-13%2B%20%C2%B7%20Apple%20silicon%20%26%20Intel-555555?logo=apple)
[![Donate](https://img.shields.io/badge/Donate-PayPal-00457C?logo=paypal)](https://www.paypal.com/donate/?business=9XVP453VRC5GC&no_recurring=0&currency_code=EUR)

<br clear="left">

![The front panel](docs/images/front-panel.png)

*The front panel. On the left the main screen: a meter and a line for each
band, then the bandscope and waterfall. In the middle the sub-screen with
the filter scope, and the two tuning knobs. On the right, the receive
controls for the main band and the sub band.*

The keys, knobs and meters look and work like the ones on the radio, and
you can move, resize and hide the groups of controls and save your own
layouts. Both receivers come through at once: the radio's USB sound has the
main band on the left and the sub band on the right, and you can hear them
in separate ears or mixed. CAT control and audio go over the radio's USB
cable, and the bandscope comes over your network.

The TS-990S sends no sound over its network port, so for operating away
from home there is the **TS-990S Remote Relay**: a small program on a
Raspberry Pi or a Windows PC beside the radio that sends both receivers'
sound to your laptop and your transmit audio back.

## New in 1.0.8

- **FreeDV Reporter, as in FreeDV 3:** your sideband goes out with your
  frequency and other stations' show over theirs; double-click a station
  to tune to it on its sideband (USB-D for RADEV2), or **Request QSY** to
  ask one to come to you. FreeDV 3's columns, **Centre** (Ctr MHz),
  **Track**, filters on any column, the same shading, saved messages, and a
  right-click to look a station up on QRZ.com, HamQTH or HamCall or turn
  the antenna to it.
- **Audio routing fits its window:** each added output now takes two lines.

## In 1.0.7

- **RADE V2 for FreeDV**, beside the RADE most stations use today: much
  narrower, better on weak signals, your callsign sent all through the
  over, and a hint for which way to tune. The mode key reads **RADEV1** and
  **RADEV2**, as FreeDV 3 does.
- **Shape what you hear:** the EQ RACK has a **RECEIVE** side for the
  radio's audio, keeping the main and sub bands apart, and the VST HOST gets
  **Receiver**, **Listen** and **Transmitter** boxes.
- **Audio routing:** see where your audio goes, and play what you hear on up
  to four more devices, each with the main band, the sub band, both mixed,
  or stereo.
- **More in the EQ RACK:** a ten-band **GRAPHIC EQ**, four more EQ styles
  and **MULTIBAND** up to ten bands.

## In 1.0.6

**The EQ RACK asks less of slower computers.** Its windows draw only what
has changed, so an open EQ RACK leaves your computer free while nobody is
talking, and plugins keep their timing on a busy computer.

## In 1.0.5

### Updates from inside the app

The app now looks for a new version a minute after it starts, and every
six hours while it is open. When there is one, a window shows what is new
in it. **INSTALL** downloads it, checks it against the checksum published
with the release, and installs it: the app closes for the installer and
opens again when it is done, with your settings and logbook kept.
It never installs while you transmit. **ABOUT** has **CHECK NOW** and the
**Check for updates** switch. On a Mac the key is **DOWNLOAD**, and the new
disk image comes down in your browser.

### The SPE amplifier's own screen

<img src="docs/images/amp-key.png" alt="The AMP key" width="116"> &nbsp; <img src="docs/images/amp-screen.png" alt="The amplifier's own screen" width="306">

*The AMP key on the top bar is lit while the amplifier is switched on. Click
it and the amplifier's own screen opens in a small window, just as the
amplifier shows it, with its lamps. Drag it to any clear space and it opens
there again next time. Hold AMP for its settings.*

![The amplifier's front panel](docs/images/amp-front-panel.png)

*Click the screen and the amplifier's front panel opens in a window of its
own: the screen large in the middle, its keys and lamps either side, laid
out like the model that is answering. Work its menus there as you would at
the amplifier. Shown here: a real Expert 1.3K-FA in standby on 40 m.*

![Connections, Amplifier](docs/images/amp-connections.png)

*Connections > Amplifier: the amplifier's port, and keys to follow the
radio's band, go to standby when the app closes and stop the transmitter on
an alarm.*

### Your transmit signal on the scope

While you transmit, the bandscope now shows the audio you send, at your
transmit frequency and on the side your mode puts it, where the radio shows
nothing of its own.

Fixed: connecting to an SPE Expert amplifier no longer switches it on, with
clearer messages when its port is wrong or in use; and opening the VST HOST
no longer closes the app on some computers.

> **Version 1.0.5 has to be installed by hand.** Run its installer: it
> installs over your current version and keeps your settings and logbook.
> From 1.0.5 on, the app offers each new version and installs it for you.

## The EQ RACK, new in 1.0.4

![The EQ RACK](docs/images/eq-rack.png)

*The EQ RACK: the app's own transmit audio units, an EQ, compressors, a
limiter and more, with your own VST 3 plugins among them. It works like the
VST HOST. Draw a line from one unit to the next, run units side by side and
they are lined up in time, and set each unit's level with its own GAIN and
meter. ARRANGE lays the board out for you. It works on the voice this
computer sends the radio, or between an audio interface's input and its line
outputs into the radio, with a LEVEL for each. Here a Universal Audio Volt's
LINE IN 3 goes through GATE, EQ and LIMITER and out of its LINE 1 + LINE 2.*

![A unit in its own window](docs/images/eq-rack-unit.png)

*Click a unit and it opens in a window of its own, with your voice live on
its picture. Point at a style and the picture shows what it would do before
you click it.*

## A closer look

![On a wide screen](docs/images/wide-screen.png)

*On a wide screen there is room for more: the clock, RIT/XIT, power and
delay, DATA VOX and TCI readouts across the top, and the audio scope under
the bandscope.*

![The sub-screen's displays](docs/images/sub-screen.png)

*The sub-screen in four of its six displays, as the radio's S.DISP key
picks them: the filter scope with a dial, both bands with the split between
them, and the X-Y and vector scopes for tuning RTTY and PSK.*

![A press-and-hold screen](docs/images/held-key.png)

*Keys work as they do on the radio: press for one thing, hold for another.
Holding FIL opens the receive filter screen, with the roofing filter, IF
shape and AF filter.*

![Logging a QSO](docs/images/log-qso.png)

*Logging a QSO: the frequency and mode come from the radio, the country
and zones from the call, and QRZ.com fills in the rest. Worked before, by
band and mode, is on the right.*

![The logbook's map](docs/images/logbook-map.png)

*The logbook's map: countries confirmed, worked and still to work.*

![Propagation](docs/images/propagation.png)

*Propagation: band conditions, the nearest ionosondes and the greyline,
updated every quarter of an hour.*

![Setting the radio up for FT8](docs/images/ft8-setup.png)

*Setting the radio up for FT8 in one go, and putting it all back after.*

![Memory channels](docs/images/memory-channels.png)

*The radio's memory channels: read, stored, copied and cleared from the
computer.*

![The VST HOST](docs/images/vst-host.png)

*The VST HOST: your audio interface's inputs through your VST 3 plugins and
out of its outputs, in a row or side by side, with every delay lined up.
While it is on, MIC sends what comes out of it. ASIO drivers work here, and
can also be chosen for Listen and Mic in.*

![The Audio Analyser](docs/images/audio-analyser.png)

*The Audio Analyser: what you receive, or your own transmit audio, in a
window of its own, with four holds to compare before and after, THD and
signal-to-noise, and levels and loudness.*

## Download

From the [latest release](https://github.com/lmacc/Kenwood-TS-990-Releases/releases/latest):

- **TS-990S-Desktop-&lt;version&gt;-setup.exe**: the Windows installer, for
  Windows 10 and 11 (64-bit).
- **TS-990S-Desktop-&lt;version&gt;-macos.dmg**: for macOS 13 and later, on
  Apple silicon and Intel Macs.
- **TS-990S-Remote-Relay-raspberry-pi.tar.gz**: the Remote Relay for a
  Raspberry Pi beside the radio. The Windows relay comes with the installer.
- **SHA256SUMS.txt**: a checksum for each file.

> **"Windows protected your PC"?** The installer isn't signed. Click
> **More info**, then **Run anyway**. On a Mac, the README in the disk image
> says how to open it the first time.

## Before you start

- Kenwood's virtual COM port driver installed, so the radio's USB ports
  appear.
- On the radio: menu **7-01** (USB baud rate) at **115200**, and menu
  **7-16** (USB audio output) at **Normal**, so the two receivers come
  through apart.
- For the bandscope over your network, or for using the radio over the
  network: the radio's LAN screen set up (MENU, then LAN), with its IP
  address, Administrator ID and password. Change the password from
  Kenwood's default.

The user guide, inside the application under **ABOUT**, then **USER GUIDE**,
covers every control and how to set everything up, with pictures.

## Licence keys

Free to use, and free to pass on unchanged. After three weeks it reminds you
to consider a donation. A donation of EUR 20 or more gets you a licence key
for your computer, which ends the reminders, with free updates for life.
**ABOUT**, then **LICENCE KEY**, shows your computer's code: put it in the
note with your donation. TS-990S Desktop has keys of its own; a TS-890S
Desktop key does not unlock it.

## Use at your own risk

TS-990S Desktop is provided "as is", without warranty of any kind. It
controls a radio transmitter, and you use it entirely at your own risk. To
the fullest extent the law allows, I accept no responsibility or liability
for any damage, loss or harm arising from its use or from being unable to
use it. That includes damage to your radio, amplifier, antenna or other
equipment, loss of data, and interference caused to others. You are
responsible for your station: for how it is set up, and for operating it
within your licence and the regulations that apply to you.

## Problems and suggestions

Please use [Issues](https://github.com/lmacc/Kenwood-TS-990-Releases/issues).
Say which version you have (ABOUT shows it, with the radio's firmware), and
copy in what the CAT log at the bottom of the window says.

73, Leslie EI5GJB
