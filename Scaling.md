This page discusses scaling `Images` and `BufferedImages` in Java. This discusses an alternative to the `AreaAveragingScaleFilter` that is much faster.

This is related to <a href="https://github.com/mickleness/pumpernickel/wiki/Images,-Loading">loading images</a> and <a href="https://github.com/mickleness/pumpernickel/wiki/Thumbnails">thumbnails</a>.

# Background

The recommended way to scale images in Java resembles:

```
Graphics2D g = ...;
g.setRenderingHint(RenderingHints.KEY_INTERPOLATION, hint);
g.drawImage(sampleImage, 0, 0, scaledWidth, scaledHeight, null);
```

Here `hint` can be `VALUE_INTERPOLATION_BICUBIC`, `VALUE_INTERPOLATION_BILINEAR`, `VALUE_INTERPOLATION_NEAREST_NEIGHBOR`.

The problem with this approach is: once you scale below 50%, even the highest-quality hint (bicubic) looks bad. It looks very pixelated/aliased.

Alternatively there's another way to scale an image (BufferedImage or not) in Java:
```
Image img = srcImage.getScaledInstance(destWidth, destHeight, Image.SCALE_SMOOTH);
```

This looks great, but it is *very* slow.

The Pumpernickel project includes a <a href="https://github.com/mickleness/pumpernickel/blob/master/src/main/java/com/pump/image/pixel/Scaling.java">`Scaling`</a> class that outperforms `Image.getScaledInstance(..)` but still looks smooth.

# Performance

The following chart shows the execution time it took to scale a 2,000 x 1,500 pixel image to 80 x 60 pixels ten times.

<img src="https://docs.google.com/spreadsheets/d/e/2PACX-1vTilcHgX8FyOhqsy-xa4cYmYPZyb0fWsCITQ9e5Eq0PVfSEK77FV9qePYSfYUuxbe2qjQ6uK6UlMY0a/pubchart?oid=1154731601&format=image">

The "GraphicsUtilities" approach is discussed more below. This chart only features scaling implementations that produce smooth results, so it doesn't include a model that simply paints to a `Graphics2D`.

# Code Sample

The simplest usages of the Pumpernickel scaling code resembles:

```
Image myImage = ...;
Dimension maxSize = new Dimension(80, 80);
ImageType imageType = ImageType.TYPE_INT_ARGB;
BufferedImage dest = Scaling.scaleProportionally(myImage, maxSize, imageType, null);
```

You could also pass in a `null` image type, and then the resulting image will match the incoming source image. Scaling pixels smoothly already requires separating pixels into their RGB channels, so this is a good (meaning "efficient") occasion to change the pixel format since we have to reencode RGB data anyway.

# GraphicsUtilities

In <a href="https://www.amazon.com/Filthy-Rich-Clients-Developing-Applications/dp/0132413930">Filthy Rich Clients</a> Romain Guy offered a work-around to the pixelation problem with the `Graphics2D` approach:

The interpolation hints look great as long as you scale up to 50%. So he proposed an iterative scaling model: if you want to scale to 12.5%, then scale by 50% three times.

(Note: while researching this article I've also seen this basic approach attributed to Chris Campbell.)

This was written up in his `GraphicsUtilities` class, which was released under a LGPL license. I adapted it for this comparison. This is an elegant solution, but (as expected) creating n-many scaled copies to achieve your goal is going to be expensive.

# Image.getScaledInstance(..)

Internally (among the JDK developers): the performance of this method is a well-known pain point.

I highly recommend reading <a href="https://bugs.openjdk.org/browse/JDK-6196792">OpenJDK ticket 6196792</a> and its comments. The original ticket reads:
> Some time ago, when I found that my image scaling was incredibly slow, I was told by the 2D team that using Image.getScaledInstance() was not recommended any more. The preferred approach is to create a new Image and paint to it, scaling on the fly, to take advantage of faster loops.
>
> I am still seeing people using getScaledInstance() and I've been trying to correct them. But we need to fix this in our API. Either a) by deprecating the old method, b) documenting the preferred approach, c) changing the implementation to use the new faster loops.

The comments are very informative/insightful, but they don't really stray into the specific topic of *this* wiki. (That is: that discussion focuses on discouraging the use of `getScaledInstance`, but it doesn't explore how interpolation hints break down once you scale past 50%.) The first three comments all come from Chris Campbell, who may also be one of the developers to pioneer the GraphicsUtilities-like work-around.

Also there are some weird design flaws lurking in the `AreaAveragingScaleFilter`. For example: if an `ImageProducer` delivers hints saying that it will deliver pixels in a random order, then the `AreaAveragingScaleFilter` simply gives up gives you a nearest-neighbor implementation. So you may (reasonably) think you're getting a slow, high-quality rendering but you don't. Or (perhaps worse?) if an `ImageProducer` doesn't offer any hints (which are optional) but then delivers pixels in a random order: you'll get an exception. This may be me being nitpicky, though, because I don't think many people write new `ImageProducers` very often. (I <a href="https://mail.openjdk.org/pipermail/client-libs-dev/2023-April/011717.html">briefly tried</a> discussing this with the open source community, but nobody seemed very interested.)

# Pumpernickel Implementation

The Pumpernickel <a href="https://github.com/mickleness/pumpernickel/blob/master/src/main/java/com/pump/image/pixel/Scaling.java">`Scaling`</a> class is a set basically a set of static helper methods. The <a href="https://github.com/mickleness/pumpernickel/blob/master/src/main/java/com/pump/image/pixel/ScalingIterator.java">`ScalingIterator`</a> is the class that does the real work.

The <a href="https://github.com/mickleness/pumpernickel/blob/master/src/main/java/com/pump/image/pixel/ScalingIterator.java">`ScalingIterator`</a> class filters another <a href="https://github.com/mickleness/pumpernickel/blob/master/src/main/java/com/pump/image/pixel/PixelIterator.java">`PixelIterator`</a> on the fly. It collects as many rows as it needs to write one row of scaled image data. (For example: it may require reading 10 rows of the source image to produce one row of the output image.)

One of the primary use cases for this implementation was: I wanted to browse a folder of megapixel images and efficiently create thumbnails. It would be very wasteful to load each megapixel image fully into memory to create each thumbnail, so this implementation lets us keep our memory footprint as light as possible.

Now what "as light as possible" means can vary. The <a href="https://github.com/mickleness/pumpernickel/blob/master/src/main/java/com/pump/image/pixel/PixelIterator.java">`PixelIterator`</a> can only be as efficient as the source data it's reading from. Empirically we *happen* to get pixels in a top-down-left-right order very often, which gives us great performance. That may change, and if it does: it loads *all* pixels into memory before it begins scaling.

The actual math this implementation uses may be considered a little imprecise. But the general intent is: it tries to average all the source pixels together (as a rectangle) to produce one pixel of output. This probably (as the name implies) is very similar to Java's `AreaAveragingScaleFilter`, although I haven't compared the two in detail.

(This <a href="https://github.com/mickleness/pumpernickel/blob/master/src/main/java/com/pump/image/pixel/ScalingIterator.java">`ScalingIterator`</a> also supports scaling *up*, but that's outside the scope of this wiki article.)

Also if the `Scaling` class is tasked with creating a thumbnail of a `File` or `URL`, and that file embeds a thumbnail, then it may use that embedded thumbnail (which makes it even faster).

# Other Scaling Models

If you have any suggestions for alternative scaling models to compare against: please email me.

For the sake of this comparison: I also tested a <a href="https://github.com/rkalla/imgscalr">imgscalr</a> jar and a <a href="https://github.com/coobird/thumbnailator">Thumbnailator</a> jar: both took longer (for all image types) than the GraphicsUtilities model.