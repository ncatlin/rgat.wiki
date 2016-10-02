##rgat

rgat is currently compiled with Visual Studio 2015

You will need:

+ [The Capstone Framework Core Engine](http://www.capstone-engine.org/download.html)

+ Allegro 5, which can be installed with the NuGet package manager

Includes should look similar to this:
+ [path]\tracevis\capstone\include
+ [path]\\tracevis\packages\Allegro.5.2.0.0\build\native\include
+ [path]\tracevis\tracevis\headers
+ [path]\tracevis\Agui-master\include

libraries:
+ [path]\tracevis\capstone;
+ [path]\allegro\bin;
+ [path]\allegro\lib

shlwapi.lib needs to be linked in too

The following Allegro addons need to be included: Image, Truetype Font, Primitives, Dialog, Font

Precompiled headers are disabled



##drgat

This lives [here](https://github.com/ncatlin/drgat)

My efforts to build drgat to work on Windows 10 have [failed](https://groups.google.com/forum/#!topic/dynamorio-users/2X4SYFrOMgk), so it's compiled with Visual Studio 2012.

You will need 
+ [Dynamorio](https://github.com/DynamoRIO/dynamorio/wiki/Downloads) including headers and libraries from both the base directory and the ext directory

