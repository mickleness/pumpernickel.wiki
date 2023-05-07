This page discusses an approach to render `BufferedImages` so they can appear as if they're on a 3D plane.

# Introduction

The `AffineTransform` is the default Java tool to transform your images. It supports scaling, rotation, and shearing.

Without going into the math in detail, I prefer to think of it like this: if you tell me where you want three corners of an image to be, we can mathematically derive an `AffineTransform`. And what happens to 4th corner? It always mirrors the opposite corner.

The <a href="https://docs.oracle.com/cd/E17802_01/products/products/java-media/jai/forDevelopers/jai-apidocs/javax/media/jai/PerspectiveTransform.html">`PerspectiveTransform`</a> can model a transform that customizes *all four corners*. We need this to achieve a perspective distortion on your images to really give it a 3D feel.

The `AffineTransform` is built in to nearly all levels of Java graphics. But the <a href="https://docs.oracle.com/cd/E17802_01/products/products/java-media/jai/forDevelopers/jai-apidocs/javax/media/jai/PerspectiveTransform.html">`PerspectiveTransform`</a> isn't.

So to achieve 3D transformations: I wrote my own rendering implementation. This was all written around, what, 2010? Maybe earlier? There are probably (surely?) better alternatives to this now. I haven't tried JavaFX, but I hear it is supposed to have 3D rendering options too. If any library can leverage GPUs or native rendering tools: that's an exciting option worth exploring too.

But what I have here works, so until I do another deep dive into this topic I'm not going to let it go. In total I think these classes weigh in at under 50 KB, so I consider this a simple light-weight solution for the time being.

# `ImageContext`

The <a href="https://github.com/mickleness/pumpernickel/blob/master/src/main/java/com/pump/image/ImageContext.java">`ImageContext`</a> is an abstract class with the method:

```
public abstract void drawImage(BufferedImage img, Point2D topLeft,
			Point2D topRight, Point2D bottomRight, Point2D bottomLeft);
```

Usage resembles:

```
BufferedImage dest = [..];
try (ImageContext context = ImageContext.create(dest)) {
    context.setRenderingHints(renderingHints);
    context.drawImage(img, topLeft, topRight, bottomRight, bottomLeft);
}
```

If we ever do add support for faster/native implementations: we can just tell the <a href="https://github.com/mickleness/pumpernickel/blob/master/src/main/java/com/pump/image/ImageContextFactory.java">`ImageContextFactory`</a> to start providing a new alternative subclass of <a href="https://github.com/mickleness/pumpernickel/blob/master/src/main/java/com/pump/image/ImageContext.java">`ImageContext`</a>. (That is: we can write rendering code and swap out the 3D engine as needed over time.)

Currently there are two <a href="https://github.com/mickleness/pumpernickel/blob/master/src/main/java/com/pump/image/ImageContext.java">`ImageContext`</a> subclasses: the <a href="https://github.com/mickleness/pumpernickel/blob/master/src/main/java/com/pump/image/BasicImageContext.java">`BasicImageContext`</a> and the <a href="https://github.com/mickleness/pumpernickel/blob/master/src/main/java/com/pump/image/SCImageContext.java">`SCImageContext`</a>. I wrote the former and Werner Randelshofer generously contributed the latter. And honestly: I forget what differentiates each. If anyone wants to explore this with me: plase feel free to email me and maybe I can dust this off.