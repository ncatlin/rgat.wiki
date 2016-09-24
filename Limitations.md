##Graph density

Some programs are very very big, which makes presenting them all at once difficult.

rgat works best when its targets are split over multiple:

* Threads - Each gets their own graph
* Processes - Each gets their own list of graphs
* Shared Libraries - Big blocks of code are reduced to a single external marker. 

rgat runs into issues with:

* Statically linked targets doing all of their work in a single thread 

  ![](http://i.imgur.com/fdiKkZQ.png)

  + If it's possible to find and exclude the library code from instrumentation, that would be great.
  + Being able to select and hide certain portions of the graph could also work.


Trace processing rate