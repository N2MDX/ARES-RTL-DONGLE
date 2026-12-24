ARES-RTL v1.0.3 by N2MDX - receive-only SDR program for RTL-SDR USB dongles

FIRST TIME
 1. Unzip this package to a normal folder, for example C:\ARES-RTL. Run SETUP.bat, then RUN.bat.
 2. Plug in the dongle. Click CONNECT. If the dongle shows "driver OK", skip to step 4.
 3. Click GET ZADIG DRIVER and run Zadig.
    Options > List All Devices. Choose "Bulk-In, Interface (Interface 0)".
    Make sure the USB ID is 0BDA 2838 (or 0BDA 2832), choose WinUSB, click Install.
    Do not choose any other device: that would replace its driver.
 4. Click REFRESH, then CONNECT.

The RTL-SDR program files (rtl_tcp) are included. You do not need to download them.
No ExtIO file is needed.

AFTER THAT
 Plug in the dongle and press PWR.

HF (BELOW 24 MHz)
 RTL-SDR Blog V3, V4 and V4 Lite are handled automatically.
 Most other dongles do not receive below about 24 MHz.

IF SOMETHING GOES WRONG
 Click CONNECT, then COPY LOG, and paste the text into your message.

THIRD-PARTY SOFTWARE
 The rtl-sdr folder holds rtl_tcp and rtlsdr.dll from the RTL-SDR Blog project. They are separate
 programs under the GNU GPL version 2 or later. See LICENSE-README.txt in that folder.
