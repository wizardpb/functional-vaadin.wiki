# The Problem
Vaadin has a number of advantages over more traditional Javascript based frameworks, especially for business applications, but constructing an interface generally requires a lot of code - lots of .setXXX calls, temporaries to hold various sub-parts before they can be added to containers, along with more setter calls. This obscures the essence of the interface, making the code hard to read, understand and maintain.

It also requires that the UI be event driven. In a simple interface, this is not so much of a problem, but as it grows, and multiple UIs become involved, the usual problems of event storms, unexpected behavior and difficulty of debugging raise their ugly heads.

Functional Vaadin is intended to solve these two problems

# A Solution
I've looked to two fairly well known techniques to solve these two issues: a homoiconic DSL for definition of the UI structure, and an FRP solution for defining the behavior. The intention is that together, these two can be used to produce a definition of a complex UI which is easy to understand and reason about.