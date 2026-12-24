ARES-RTL v1.0.2 by N2MDX - receive-only SDR program for RTL-SDR USB dongles
UPDATE 12-23-26 - ADD THIS FILE TO FOLDER ExtIO_RTLTCP_improved2.dll

FIRST TIME
 1. Unzip this package to a normal folder, for example C:\ARES-RTL
 2. Run SETUP.bat, then RUN.bat.
 3. Click CONNECT. In step 1 click GET RTL-SDR FILES and download Release.zip.
    Unzip it into the "rtl-sdr" folder next to ARES-RTL.exe.
 4. Plug in the dongle. Click GET ZADIG DRIVER and run Zadig.
    Options > List All Devices. Choose "Bulk-In, Interface (Interface 0)".
    Make sure the USB ID is 0BDA 2838 (or 0BDA 2832), choose WinUSB, click Install.
    Do not choose any other device: that would replace its driver.
 5. In ARES-RTL click REFRESH, then CONNECT.

AFTER THAT
 Plug in the dongle and press PWR.

HF (BELOW 24 MHz)
 RTL-SDR Blog V4: works as it is, with the RTL-SDR Blog files from step 3.
 RTL-SDR Blog V3: direct sampling is switched on automatically.
 Most other dongles do not receive below about 24 MHz.

IF SOMETHING GOES WRONG
 Click CONNECT, then COPY LOG, and paste the text into your message.
