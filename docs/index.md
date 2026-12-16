---
_layout: landing
---

<center>

# SkyRoof v.1.60

A Windows application for Hams and satellite enthusiasts

**open source**

_Copyright &copy; 2025 - 2026 Alex Shovkoplyas, VE3NEA_

![email](images/email_me.png)

<br><br><br>
[
![Main Window](images/main_window_TH.png)
](images/main_window.png)
<br><br>
</center>

## Features

SkyRoof combines satellite tracking and SDR functions in one application, which opens some interesting possibilities.
<br>
For example, all satellite traces on the waterfall are labeled with satellite names, the boundaries of the transponder
<br>
segments follow the Doppler shift, and all frequency tuning is done visually, with a mouse.

The main features of SkyRoof are:

- detailed information about all satellites that transmit in the Ham bands;
- satellite tracking in real time;
- pass prediction for the selected satellites;
- visual representation of the current satellite position and future passes, using:
  - Sky View - the view of the sky from your location;
  - Earth View - the view of the Earth from the satellite;
  - Time Line - the satellite passes on the time scale;
  - Pass List - the details of the predicted passes;
- SDR-based waterfall display that covers the whole satellite segments on the VHF and UHF bands, with zoom and pan;
- SDR-based SSB/CW/FM receiver with RIT and Doppler tracking;
- audio and I/Q output to external programs via VAC or UDP;
- frequency scale with satellite names and transponder segments, Doppler-corrected;
- built-in telemetry decoder for FSK, AFSK, GFSK, GMSK and BPSK downlinks, with automatic frame submission to the SatNOGS network;
- built-in SSTV image decoder for the Robot and PD modes, with no external program required;
- built-in SSDV image decoder that rebuilds the pictures sent as data in the telemetry stream, and can
  combine the receptions of several passes into one picture;
- decoding and playback of the Codec2 voice messages that satellites transmit in their telemetry frames;
- FT4 Console for making FT4 contacts through linear-transponder satellites, without an external program;
- QSO logging with ADIF export, and a QSO Scheduler;
- audio recording of satellite passes;
- CAT control of an external transceiver;
- antenna rotator control.

The program can work without an SDR, or even without any radio at all, but many useful functions are not available in this mode.

## Discussion Group

- [SkyRoof](https://groups.google.com/g/skyroof) at Google Groups

## See Also

- [System Requirements](users_guide/system_requirements.md)

- [User's Guide in Spanish](https://www.qsl.net/e/ea4bas//Manual/SkyRoof%20Manual_%20sp.pdf) TNX Miguel EA4BAS

- [Setting Up Remote Access to SDR](https://groups.google.com/g/skyroof/c/ru5Pc9mim0w) TNX Paolo IZ1MLL

- [SkyRoof / ACLog plugin](https://github.com/KV5J/SkyRoof-ACLog-Plugin) TNX Keith KV5J

- [SoapySDR driver for FUNcube pro+](https://github.com/Zl9x/SOAPYFCDPP-Windows) TNX Mark ZL3AB

- [SoapySDR driver for FlexRadio 6600](https://github.com/ea5wa/FlexSkyBridge) TNX EA5WA

- [IC-9700 CAT Test](https://github.com/MaxMalaroda/IC9700cattest) TNX Max IV3ZXF
