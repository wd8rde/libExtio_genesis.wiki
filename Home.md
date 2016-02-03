Welcome to the libExtio_genesis wiki!
I think I need to start writing some of this down...

The code used in this library was created to be able to leverage the support of the Windows base EXTIO*.dll API used in many SDR applications on WIndows, but which was not available on Linux. So, as I am want to do, I chose the path of least resistance and implemented the DLL's API as a Linux .so file. I have extended the API where I needed to, so look at the extio.h file to see what my current API implementation is.

The Extio DLL API is described here: <http://www.winrad.org/bin/Winrad_Extio.pdf>

For an explanation of what I found out about the USB protocol that controls the Genesis SDR see: [[Genesis G59 USB Control Protocol|Genesis G59 USB Control Protocol]]