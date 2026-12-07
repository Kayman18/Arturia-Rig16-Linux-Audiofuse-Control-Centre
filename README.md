# AudioFuse 16Rig Linux Control Centre · BETA RC

An independent Linux desktop control panel for the Arturia AudioFuse 16Rig. Mix analog, ADAT and USB channels, patch sources to destinations, and manage presets stored on the interface. The app reads the rig’s channel names when it connects.

![Main Mix with nine named channel strips and the Phones, Monitor and Main Master outputs](docs/screenshots/main-mix-beta-rc.png)

*BETA RC on a connected 16Rig. Each analog strip has Mute, Solo and PAD (P). USB 1/2 sits beside the analog channels, followed by Phones, Monitor and Main Master.*

## Install on Linux

Download **AF16Rig-Linux-Control-BETA-RC.zip** from the [BETA RC release](https://github.com/Kayman18/Arturia-Rig16-Linux-Audiofuse-Control-Centre/releases/tag/beta-rc) and extract it. This is a ready-to-run Python application package; no compilation is needed. You can also clone the repository or use **Code → Download ZIP**. Open a terminal in the folder containing `run.sh`. The application uses Python 3, Tk, system libusb and ALSA. On CachyOS or Arch Linux you can install the dependencies with:

```sh
sudo pacman -S --needed python tk libusb alsa-lib
```

With the 16Rig connected by USB, run:

```sh
bash setup-usb-access.sh
bash install-desktop.sh
```

Open **AF16Rig Linux Control** from the applications menu. The first script installs a udev rule for the 16Rig MIDI/control USB device. The second installs the application for your user, including its boxed 16 RIG icon. You can then move or delete the downloaded folder. To update, close the app and run the installer from the new copy.

You can also run it directly with `bash run.sh`, or explore the interface offline with `bash run.sh --demo`.

## Using the mixer

### All 16 analog inputs in one view

The Linux Main Mix view brings analog inputs 1–16 together instead of splitting them into separate 1–8 and 9–16 pages. That split is a presentation choice, not an eight-channel limit on hardware control: the app addresses the mixer channels individually and displays them together.

Linked stereo pairs share a strip, so all 16 analog inputs occupy eight strips when paired. The USB 1/2 return stays on the same Analog page, followed by Phones, Monitor and Main Master. The layout fits the visible strips to the available window width; unlinking pairs adds individual channel strips. ADAT and the other USB returns remain on their own banks.

### Controls

- **Main Mix and Cue Mix** have separate faders, sends, pan, mute and solo. The Analog page includes the USB 1/2 return so you can adjust computer playback alongside the hardware inputs.
- **Front and rear inputs** expose the controls available for the selected source. Linked pairs share a gain knob. The Phones, Monitor and Main Master strips sit together at the right.
- **Routing** presents a patchbay. Select one of eight cable colours, then drag a cable between compatible jacks.
- **Presets** reads, names, saves and loads presets on the device. Mixer scenes are files on your computer. Open a scene to preview differences before recalling them. Sample-rate changes require internal clock and idle ALSA streams.

## How it works

The desktop interface is written in Python and Tk. Its native backend uses the system libusb library to send control requests directly to the 16Rig's MIDI/control USB device (`1c75:af21`). Arturia's Windows application, Wine and an HTTP bridge are not needed to run it.

Audio travels through Linux's audio stack separately from these control requests. ALSA exposes the audio interface, while your audio server or DAW manages its streams and buffering. This app changes the interface's mixer, routing and supported device settings; it does not process or relay your audio. The CLOCK page reports ALSA period and buffer sizes when streams are open. Those readings are not a separate device buffer control.

The app reads device state and channel names on connection, polls for changes, and checks supported writes against hardware readback. A background worker handles device communication while the interface updates its controls and meters. A successful USB transfer alone is not treated as proof that a setting changed.

Device discovery uses the model's USB identifiers rather than a particular owner's serial number or channel names. It is intended for compatible AudioFuse 16Rig units, although the hardware checks reported below were performed on the development unit; other firmware versions and Linux setups still need testing.

## What we built

Development began with native USB communication and monitor controls, then expanded through hardware readback and repeated device testing to input controls, stereo links, the Main and Cue mixers, aux sends, routing, meters, channel names and device presets. The interface was refined around the actual workflow: smooth faders and knobs, one control for a linked pair, PAD beside Mute and Solo, USB 1/2 on the Analog page, and dedicated Phones, Monitor and Main Master strips.

The routing page uses a modular-style patchbay with draggable cables and eight selectable colours. Device presets remain stored on the 16Rig; file-based mixer scenes provide a separate way to preview and recall settings on the computer. Linux desktop installation includes an application-menu launcher and the boxed 16 RIG icon.

This is an independent community project, not an official Arturia application. The BETA RC package contains the application, launch/setup scripts, icons and documentation without the old testing utilities and accumulated test reports.

## BETA RC test results

These are recorded development results, not a claim that the full hardware suite was rerun for this documentation/package release:

| Check | Result |
| --- | --- |
| Automated suite on the BETA RC source | 1,388 passed |
| Desktop GUI on the TEST167 base used for BETA RC | 61 of 61 passed on CachyOS, with zero callback errors (Python 3.14.9, Tk 8.6.16) |

Two physical desktop checks remain: confirm a scene recall on the 16Rig (input sources, stereo links and sample rate), and confirm the installed app's menu entry and taskbar icon on the desktop.

MIDI Learn and immersive/bass management are outside this release. Phantom-power control remains unmapped.
