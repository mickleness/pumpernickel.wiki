This page discusses reading and writing BMP image files in Java.

# Pumpernickel Performance

The <a href="https://docs.oracle.com/javase/8/docs/api/javax/imageio/ImageIO.html">`ImageIO`</a> classes have built-in support for BMP. Their file format support is more thorough/robust, but the Pumpernickel codebase offers <a href="https://github.com/mickleness/pumpernickel/tree/master/src/main/java/com/pump/image/bmp">BMP classes</a> that are a little bit faster.

I wrote a simple test that created a 4,000 x 3,000 pixel opaque image and encoded/decoded it 50 times. The median execution time for both models is:

![The Pumpernickel code took 75% of the time to read a BMP image.](https://docs.google.com/spreadsheets/d/e/2PACX-1vTHLMKFI3RmdxExOtzT5gVi9jKZvzhdt0uKNSZsceXwS0s8_oPBDGY3C906uY0tlVg7Ozz1pxBXHAy5/pubchart?oid=915380203&format=image)

![The Pumpernickel code took 30% of the time to read a BMP image.](https://docs.google.com/spreadsheets/d/e/2PACX-1vTHLMKFI3RmdxExOtzT5gVi9jKZvzhdt0uKNSZsceXwS0s8_oPBDGY3C906uY0tlVg7Ozz1pxBXHAy5/pubchart?oid=1155564530&format=image)

Also the Pumpernickel's <a href="https://github.com/mickleness/pumpernickel/tree/master/src/main/java/com/pump/image/bmp">BMP architecture</a> uses its <a href="https://github.com/mickleness/pumpernickel/blob/master/src/main/java/com/pump/image/pixel/PixelIterator.java">`PixelIterator`</a> interface, which means it can read and write images that don't have to be fully loaded into memory. (See the "<a href="https://github.com/mickleness/pumpernickel/wiki/Scaling">Scaling</a>" wiki for more details.)

# Background / Context

BMPs (in my experience) are not as widely used and JPGs and PNGs, but they're common enough to discuss supporting.

I didn't actually intend to write my own BMP support. It happened by accident, and then I kept it around once I realized it was a little bit faster and included better (or "different") transparency support.

Sometime back in the 2000's I helped write an animation playback tool, and we found (at the time) it was faster to cache raw `BufferedImage` data to temp files than to render our frames in real-time. After a few weeks of that we reasoned, "Well, if we're already dumping the pixels to a file, and if that's basically what uncompressed BMP files do, then why not wrap our data in a BMP file so we can debug playback problems better?"

# Limitations

The Pumpernickel implementation only supports very primitive BMP files. There are multiple versions of the BMP file format, and I only set out to support what is basically the "v1.0" specification. (That is: I use the 26-byte "OS/2"-style header.) I chose this header primarily because it doesn't include compression, but there are probably other valuable features I'm missing out on too.

# Alpha Support

Alpha support is surprisingly complicated.

The specification I'm using includes a field for `bitsPerPixel`, but officially it should only use a handful of values, where the max is 24. At 24 bpp you get the standard 8 bits (0-255) for red, green, and blue. (This specification was written in the 90's (or maybe 80's?), so it predates popular alpha channel usage.)

If you pass the Pumpernickel classes an image with an alpha channel, then it populates the `bitsPerPixel` field with 32 and encodes all 4 channels. This works, and many modern apps support this... but it is technically a violation of the file format specification.

The `ImageIO` implementation is stricter. If you ask it to encode an ARGB image as a BMP file: it simply returns `false`:
```
// this returns true for RGB images, and false for ARGB images
ImageIO.write(image, "bmp", file)
```

Also it will throw an exception if it attempts to decode an ARGB image. Which means: the Pumpernickel project can write BMP files that ImageIO can't read. (Although a critic could argue that what we're writing are not strictly "BMP files".)

So... do with that information what you will. Another takeaway might be: the Pumpernickel classes can read the BMP files it writes, which includes RGB or ARGB images.

# Code Sample

The Pumpernickel classes can be invoked statically similar to the `ImageIO` classes:

```
QBufferedImage bufferedImage = BmpDecoder.read(file);
...
BmpEncoder.write(bufferedImage, file);
```

You can also iterate over one row of pixels at a time:

```
BmpDecoderIterator iter = BmpDecoderIterator.get(in);
byte[] array = new byte[iter.getWidth() * iter.getPixelSize()];
while (!iter.isDone()) {
    iter.next(array, 0);
    [process array]
}
```
