This page discusses reading and writing BMP image files in Java.

# Background / Context

BMPs (in my experience) are not as widely used and JPGs and PNGs, but they're common enough to discuss supporting.

## Preexisting Support

### ImageIO

#### Code Sample
```
BufferedImage bufferedImage = ImageIO.read(file);
...
ImageIO.write(bufferedImage, "bmp", file);
```
#### Discussion

Java's ImageIO classes have robust support for BMP images.

### Java AWT

Java's AWT classes support PNG, JPG and GIF images, but they do not support BMP images. So this call fails for BMP images:
```
Image image = Toolkit.getDefaultToolkit().createImage(bmpURL);
```

# Pumpernickel

The Pumpernickel project includes its own code for reading and writing simple BMP images.

## Code Sample

The simplest usages resemble:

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

## Comparison

There are advantages and disadvantages to both models.

The advantages of the Pumpernickel model include:
1. It's faster.
2. It supports the `PixelIterator` interface for optimized scaling.
3. It supports `BufferedImage.TYPE_INT_ARGB` images.

The advantages to the ImageIO model include:
1. (I assume?) it adheres to the file format specification better.
2. (I assume?) it's a stable, well-tested product.

### Performance

Reading and writing `BufferedImages` is faster using the Pumpernickel classes.

I wrote a simple test that created a 4,000 x 3,000 pixel opaque image and encoded/decoded it 50 times. The median execution time for both models is:

![The Pumpernickel code took 75% of the time to read a BMP image.](https://docs.google.com/spreadsheets/d/e/2PACX-1vTHLMKFI3RmdxExOtzT5gVi9jKZvzhdt0uKNSZsceXwS0s8_oPBDGY3C906uY0tlVg7Ozz1pxBXHAy5/pubchart?oid=915380203&format=image)

![The Pumpernickel code took 30% of the time to read a BMP image.](https://docs.google.com/spreadsheets/d/e/2PACX-1vTHLMKFI3RmdxExOtzT5gVi9jKZvzhdt0uKNSZsceXwS0s8_oPBDGY3C906uY0tlVg7Ozz1pxBXHAy5/pubchart?oid=1155564530&format=image)

The original motivation for writing my own encoder/decoder (sometime in the 2000's) was actually performance-based. We were developing a program that had to create a play back animations. At the time we found it was faster to cache frames to the temp folder and read them back in real time than to render them in real time.

At first we just used a raw dump of byte/int arrays, but then we decided encoding them as BMPs was *nearly* the same amount of computation, and it would help us debug other issues if we could easily read those images.

### Iterating Over Rows

Iterating over one row at a time is a subtle advantage that primarily benefits:
1. Scaling
2. Converting Image Types

See the `PixelIterator` wiki for more information.

### TYPE_INT_ARGB Images

The ImageIO implementation doesn't support `BufferedImage.TYPE_INT_ARGB` images.

### Support

The Pumpernickel implementation only covers a subset of possible BMP encodings. It only supports the file header used for "Windows 2.x and OS/2 1.x" (that is: it uses an older/simpler version of the BMP file format). This file header includes a field for `bitsPerPixel`. We can store "32" in this field. And other applications (like Preview on Mac) can read the BMP file back fine. This is a relatively common practice, but it is not technically allowed for in the specification.

The ImageIO model appears to be stricter about the file header. The `BMPImageReader` throws an `IIOException` if the `bitsPerPixel` is 32 when using the simpler file header. And as far as I can tell: calling `ImageIO.write(img, "bmp", file)` silently fails if the image is `TYPE_INT_ARGB`, `TYPE_INT_ARGB_PRE`, `TYPE_4BYTE_ABGR`, or `TYPE_4BYTE_ABGR_PRE`.

What is allowed for (according to the specification) is image compression. In my experience often "BMP" is synonymous with "uncompressed raw image data", but that's not always the case. I assume the ImageIO classes take into account more nuances of the file format specification than my Pumpernickel implementation does. (I assume they had an actual *team* of people develop it. They probably even had a *budget*? Surely they'll do a deeper dive into the file format specifications than I did.)

So the Pumpernickel code is ideal for writing and reading BMPs *that it created*. But I would definitely wrap it in a try/catch block and fall back to trying ImageIO if an exception gets thrown. And ImageIO has its own shortcomings if you want to deal with translucent images.