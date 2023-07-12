This page discusses an architecture for creating thumbnails of a file in Java.

# Introduction

The `ThumbnailGenerator` is a functional interface:
```
BufferedImage createThumbnail(File file, int requestedMaxImageSize) throws Exception;
```

# Performance

The current execution time for each `ThumbnailGenerator` to create 10 thumbnails for a large (2448x3264) JPEG resembles:

<img src="https://docs.google.com/spreadsheets/d/e/2PACX-1vS-vfDBOaOv5aB_EEcxcCR3YhLTPFFYa-1kls3DvAQGWCalZ2bpGHkh2bJtCwYRbrxOjPLwClzJ6Eho/pubchart?oid=1529071574&format=image">

The generators include:
<lu><li><code>JPEGMetaDataThumbnailGenerator</code>: this extracts <a href="https://github.com/mickleness/pumpernickel/wiki/JPEG-Thumbnails,-ImageIO">preexisting embedded thumbnails</a> from a JPEG image, if possible.</li>
<li><code>ImageIOThumbnailGenerator</code>: this uses <code>ImageIO</code> classes and may optionally use <code>setSourceSubsampling(..)</code> to reduce the incoming pixels.</li>
<li><code>ScalingThumbnailGenerator</code>: this uses the <a href="https://github.com/mickleness/pumpernickel/wiki/Scaling">Scaling</a> class to dynamically create a scaled thumbnail as an image file is being read. One key feature of this design is we never need to load the entire unscaled image in memory. This class includes the option to scale the embedded JPEG thumbnail, too.</li>
<li><code>MacQuickLookThumbnailGenerator</code>: this uses Apple's <a href="https://en.wikipedia.org/wiki/Quick_Look">Quick Look</a> feature to create a thumbnail image.</li></ul>

And the most important generator is the one that multiplexes everything for you: the `BasicThumbnailGenerator`.

In this chart we see that leveraging built-in thumbnails is always the fastest option. After that I was pleasantly surprised to see `ImageIO` is the runner-up *if* it's allowed to subsample pixels. After the `Scaling` class is a reliable (if slower) option. And in last place: the Quick Look implementation uses command-line calls to ask Mac's OS for a thumbnail.

# Code Sample

The invocation is straight-forward:

```
BasicThumbnailGenerator g = new BasicThumbnailGenerator();
BufferedImage thumbnail = g.createThumbnail(myImageFile, ThumbnailGenerator.MAX_SIZE_UNDEFINED);
```

This example uses `MAX_SIZE_UNDEFINED`, which lets us grab whatever is fastest. If you need a specific size then you can pass in the exact size instead:
```
g.createThumbnail(myImageFile, 60);
```

# Discussion

Technically subsampling (what `ImageIO` offers) is not the same thing as area-averaging (which is what `Scaling` offers). When we subsample we skip every few pixels. For a photo this is probably not noticeable, but for screenshots of text it may become a problem.

Quick Look is a complex option. On the one hand: obviously Apple put a lot of time and energy into this tool. This is the only option here that can currently handle PDFs, TIFFs, etc. However it's the most expensive, time-wise. And sometimes (?) I've noticed it can create an icon in the dock (that disappears as quickly as it appears). Also the file formats Quick Look supports vary depending on what apps you've installed on your machine. (Each app can install its own Quick Look extensions.) This is both awesome (you get to support obscure image formats for free) and uncomfortable (your users may get different results on different machines, and it's hard to explain why).

For Macs there is another option that I didn't wrap up in a `ThumbnailGenerator`: the `sun.lwawt.macosx.CImage` class also lets you read images at arbitrary dimensions. If I recall correctly: it's pretty fast, too. And it can support lots of image formats. (I'm not familiar with exactly what architecture it's using; I just know it quickly descends into native code.) But I don't know how to access it without using reflection -- and I'm try to avoid reflection these days unless I have no other choice.

I also experimented with a `PythonPillowThumbnailGenerator` model that uses the <a href="https://pypi.org/project/Pillow/">Pillow</a> tool. (Thanks for <a href="https://github.com/mickleness/pumpernickel/issues/83#issuecomment-1099762503">the suggestion</a>!) I don't have the most up-to-date numbers, but in general: this is the absolute fastest option I tested *when I used it in bulk*. But I guess the overhead of setting up another process to run a Python script isn't trivial, because when I plugged it into this interface and created one thumbnail at a time: it quickly became one of the slowest implementations. So my broadest takeaway here is: all of my code here is just scratching the surface of this problem. Depending on exactly what your needs are this may or may not be a good path forward.