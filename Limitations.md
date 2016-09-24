##Graph density

Some programs are very very big, which makes presenting them all at once difficult.

rgat works best when its targets are split over multiple:

* Threads - Each gets their own graph
* Processes - Each gets their own list of graphs
* Shared Libraries - Big blocks of code are reduced to a single external marker. 

rgat runs into issues with:

* Statically linked targets doing all of their work in a single thread 

  ![](http://i.imgur.com/fdiKkZQ.png)

  + If it's possible to find and exclude the library code from instrumentation ([Issue 12](https://github.com/ncatlin/rgat/issues/12)), that would be great.
  + Being able to select and hide certain portions of the graph could also work.

* The C++ STL

Changing these two lines from:

    char runpath[] = "C:\\path\\executable.exe";
    CreateProcessA(NULL, (char *)runpath, NULL, NULL, false, 0, NULL, NULL, &si, &pi);

... to:

    std::string runpath = "C:\\path\\executable.exe";
    CreateProcessA(NULL, (char *)runpath.c_str(), NULL, NULL, false, 0, NULL, NULL, &si, &pi);`


... turns this graph:

  ![char graph](http://i.imgur.com/9xuMGiz.png)

... into this:

  ![string graph](http://i.imgur.com/X7MQzUw.png)

So spotting at and reducing that code([Issue 14](https://github.com/ncatlin/rgat/issues/12)) is a priority.

Trace processing rate