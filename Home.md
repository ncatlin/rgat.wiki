##Views

###Structure

rgats primary job is generating graphs of the instruction trace. Here is a complete graph for netcat after having received a file

![Netcat zoomed out](https://github.com/ncatlin/ncatlin/raw/master/structurenetcat1.png)

Zooming in, we can see the symbols of calls to dlls. Argument 0 of GetStdhandle is displayed.
![Netcat with visible dll calls](https://github.com/ncatlin/ncatlin/raw/master/structurenetcat2.png)

Zooming in further, we can see basic blocks broken down into instructions with their disassembly. 
![Netcat disassembly data](https://github.com/ncatlin/ncatlin/raw/master/structurenetcat3.png)

###Live activity

The instruction trace is - in ideal circumstances - displayed in real time. Here is what Firefox looks like when it's running

![Terrible resolution tiny image of live firefox execution animation](https://github.com/ncatlin/ncatlin/raw/master/firefox-live-small.gif)

The little graphs on the right are the different threads running in that process and can be selected for further analysis

###Replay

Once a trace has been recorded, it can be replayed at various speeds. Here is 7zip decompressing a file:

![7ztip replay tiny gif](https://raw.githubusercontent.com/ncatlin/ncatlin/master/7zreplay-small.gif)

rgat can record its traces in environments without 3d capability and export them for safe analysis elsewhere

###Heatmap

Watching the trace is a fairly unwieldly way of seeing where the bulk of the activity is taking place. For this rgat generates heatmaps as it builds the graph:


![gametime heatmap](https://github.com/ncatlin/ncatlin/raw/master/heatmapgametime.png)
[Heatmap of CSAW 2016: gametime.exe](https://github.com/ctfs/write-ups-2016/tree/master/csaw-ctf-2016-quals/Reverse/Gametime-50)

###Conditionals

###Divergence

##Other Features

###Highlighting

###Call log

###Preview



##Limitations

More charitably known as "areas for further research", 

* [Graph density](https://github.com/ncatlin/rgat/wiki/Limitations-(Graph-Density))

* [Trace Processing](https://github.com/ncatlin/rgat/wiki/Limitations-(Trace-Processing))

It's Win32 only at the moment: Linux and 64-bit shouldn't pose any big challenges but they can wait until this version is stable

DynamoRIO will take one look at some malware samples and say ["I'm not even gonna go there"](https://github.com/ncatlin/rgat/issues/21).