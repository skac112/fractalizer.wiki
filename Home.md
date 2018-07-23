# Introduction

The general rule of working in fractalizer is to process simple graphics to create complex ones. For this purpose, the so-called nodes are used. Node processes input graphics and creates output graphics. Node is essentially a function with "pseudo-signature":

`(graphics, graphics) => (graphics, graphics)`

where `graphics` is a sequence of graphical objects.

Nodes can be combined to create more complex nodes.

# Channels

As you can see above node proceeds a pair of graphic sequences and produces a pair of graphic sequences. Why so? 
First element in a pair is a so-called **proc channel** and second is so-called **draw channel**. Proc channel is where main drawing "logic" happens. Draw channel is for producing output. When building complex nodes, finally, graphics from proc channel should be added to draw channel to create a drawing later.
Channels are treated differently by node internals - see below.

# Set function

Although from "the outside" node is a function described above, it has some internals which determine this function. There is another function in node - the **set function**. It has the same signature as basic function ("transfer function"). Set function determines "transfer function" in such a way:

`node(proc, draw) = {
  val o = node.setFun(graphics, graphics);
  (o._1, draw ++ o._2)
}`

That means that set function determines directly an output of proc channel and determines what **will be added** to draw channel (For functional geeks - it essentially works as a Writer monad).
Such a design allows to successively add graphics to draw and simultaneously process graphics from simple to complex by e.g. splitting shapes into components.






