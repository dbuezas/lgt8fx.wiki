# The Problem
In [Issue #4](https://github.com/dbuezas/lgt8fx/issues/4), a problem with verifying LGT8F328P-SSOP20 boards was encountered.  Programmers based on the FTDI chip can program (write and verify) and verify boards.  Using a CH341 based USB to serial converter board could write, but not verify.

# The Investigation
Captures of the programming transaction were captured.  They show signifigant timing differences between the FTDI and CH341 converters.

# The Data
Put links to the capture files here.  Also add a few images of Pulseview screens.

# The Resolution
Let's hope we come up with something.