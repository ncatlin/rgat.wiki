##Performance

Trying to draw instructions on a fancy graph as fast as a CPU can execute them is always going to be a losing battle.

rgat (the visualiser) and drgat (the DynamoRIO client) use a few techniques to try and keep up:

* Minimal traces. drgat sends the opcodes of each basic block to rgat when DynamoRIO presents them. Now everytime that block is executed drgat only has to send a short descriptor of the block to the visualiser, drastically reducing the volume of trace data being transferred.

* Loop compression. drgat detects *very simple* loops and rolls them up so the only thing that needs to be sent is a single list of block descriptors and a loop counter.

However, lots of CPU bound code will fill our trace buffers very quickly and rgat is quite unpredictable in what kind of targets it will run well. Sometimes big GUI programs (which do most of their work in DLL's and many threads) will run much faster than a tiny executable.

There are lots of entertaining optimisation problems in both rgat and drgat, but the highest priority [#6](//github.com/ncatlin/rgat/issues/6) involves improving loop handling by temporarily removing instrumentation from blocks that are executed too often in sequence. 

