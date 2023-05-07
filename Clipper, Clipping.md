This page discusses the `Clipper` class for efficient clipping in Java.

# Context

The standard Java way to clip one shape to another is to use the `java.geom.Area` class:

```
Area area = new Area(myArbitraryShape);
Rectangle2D rect = new Rectangle2D.Float(x,y,w,h);
area.intersect(new Area(rect));
```

But the catch is: the `Area` class can be notoriously slow. If it represents a linear shape -- especially a simple one like a Tetris piece -- then the performance is usually OK. But as soon as you add quadratic or cubic segments: it can quickly spiral into a problem.

(As an aside: once I finally manage get the Pumpernickel repo stable enough, I want to switch gears back to <a href="https://github.com/mickleness/outline">the outline project</a> and resume working on an alternative to the `Area` class!)

# The `Clipper` Class

After observing the `Area` class in more than a few profiler outputs over the years: I decided to write my own clipping implementation. Specifically all I needed was to clip *to a rectangle*.

The <a href="https://github.com/mickleness/pumpernickel/blob/master/src/main/java/com/pump/geom/Clipper.java">`Clipper`</a> class traverses over a `PathIterator` only one time. As each segment (linear, quadratic, or cubic) is encountered: that segment is clipped to a predetermined `Rectangle2D`.

(This can create some linear paths that overlap. For example: if you trace a circle that is completely outside of a clipping rectangle, then you'll end up tracing several overlapping lines that ultimately resemble an empty/unfilled outline. These redundant (body-less) lines are automatically removed.)

This is similar to how the <a href="https://en.wikipedia.org/wiki/Sutherland%E2%80%93Hodgman_algorithm">Sutherland-Hodgman clipping algorithm</a> works, but (I think?) it is a little bit simpler. If I understand that algorithm correctly: it will require iterating over the subject shape n-many times, where n is the number of edges in the clipping polygon. Since the `Clipper` class is only interested in rectangles: it simply hardwires in the 4 lines it has to check against and iterates over the subject shape once.

# Performance

I created 2,000 shapes and measured the time required to clip them using the `Area` class vs the <a href="https://github.com/mickleness/pumpernickel/blob/master/src/main/java/com/pump/geom/Clipper.java">`Clipper`</a> class.

Also I submitted a 3rd clipping model: the "Flattened Area" uses an `Area` but always flattens the shape data (so quadratics and cubics become a series of lines).

<img src="https://docs.google.com/spreadsheets/d/e/2PACX-1vTkPb2HhnXvvuoewYfBEkAZKni_PrD42wBFl1L365gZ6_ijxoNVk15afujoYemso18_f7mXj7mQVmaQ/pubchart?oid=27668083&format=image">

<img src="https://docs.google.com/spreadsheets/d/e/2PACX-1vTkPb2HhnXvvuoewYfBEkAZKni_PrD42wBFl1L365gZ6_ijxoNVk15afujoYemso18_f7mXj7mQVmaQ/pubchart?oid=620378688&format=image">

<img src="https://docs.google.com/spreadsheets/d/e/2PACX-1vTkPb2HhnXvvuoewYfBEkAZKni_PrD42wBFl1L365gZ6_ijxoNVk15afujoYemso18_f7mXj7mQVmaQ/pubchart?oid=283151407&format=image">

In all cases: the <a href="https://github.com/mickleness/pumpernickel/blob/master/src/main/java/com/pump/geom/Clipper.java">`Clipper`</a> vastly outperforms the `Area` class. At the far extreme (the cubic test with 15 path segments): the <a href="https://github.com/mickleness/pumpernickel/blob/master/src/main/java/com/pump/geom/Clipper.java">`Clipper`</a> class is over 300x faster.

Also my test verifies that "Clipper" and "Flattened Area" render identically to the "Area" model. (Specifically: their alpha channel is allowed to deviate by 3 (out of 255), but otherwise they're identical.)

Regarding the "Flattened Area" results: the quadratic results surprised me. I guess (?) the additional overhead of creating the flattened shape can outweigh the performance benefits of working exclusively with lines -- up to a point. Then we cross that threshold (in this graph's case: that threshold happens at 10 path segments) and the "Flattened Area" outperforms "Area" consistently.