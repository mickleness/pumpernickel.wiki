This page discusses the features of the `QBufferedImage` class.

# Context

The `BufferedImage` is a vital part of any Java app with a UI. Over the years I've added a few enhancements. These may be subtle, but I think they're worth sharing.


## Serialization

The `QBufferedImage` is serializable.

I have only tested this with int and byte backed images, but in theory it should work with all BufferedImages.

Specifically:
The `QBufferedImage` class implements `Externalizable`. When serialized it calls `getRaster().getDataElements(..)` to produce a large array of its data.

On deserialization: we create a new `QBufferedImage` of the same width/height/type, read the large array back, and call `getRaster().setDataElements(..)`.

This will "work" for subimages if "working" means: "it will deserialize to create a BufferedImage that renders identically to the one that was serialized." If you want "working" to mean: a cluster of subimages that share the same parent raster should deserialize so they still share the same parent raster, then this won't work in its current state.

## Adding Properties

The `QBufferedImage` class includes a `setProperty(String, Object)` method.

This is analogous to `Image.getProperty(String, ImageObserver)`.

Now I can add small pieces of metadata to an image. For example: I can attach the filename it originated from. This is mentioned in the `toString()` method, so if it's mentioned in an exception I can immediately identify what image is associated with the error.

## `hashCode` and `equals` Support

The hashing function looks at the RGB values of 5 points (the corners + the center).

And the `equals` method checks to make sure *every* pixel between two images is identical. Also for two `QBufferedImages` to be identical: they must use the same pixel format and have the same properties.

(Note: the `ImagePixelIterator.equalPixels(Image, Image)` also helps check image equivalency. It supports different pixel formats. For example: you can compare INT_ARGB with BYTE_BGR. As long as the images would render identically it will return true. It's also capable of comparing `BufferedImages` with generic `Images`.)

## Improved ImageProducer

This may be a specific edge case, but if we ever call `bi.getSource()`: it returns a `OffScreenImageSource`.

This `ImageProducer` doesn't call `consumer.setHints(int)`. In my opinion this is a big deal, because that method signals to `ImageConsumers` whether you plan on delivering the pixels in top-down-left-right order (among other things). When I write a consumer I really need to know that.

Also this resolves <a href="https://bugs.openjdk.org/browse/JDK-4200096">this ticket</a> about silently printing a NullPointerException to System.err. I submitted a PR for this, but even if it's accepted I want the Pumpernickel codebase to stay backwards compatible for several years at a time.

To be fair, though: it is *very* rare that I ever need to call `getSource()` on a `BufferedImage`. Especially since the Pumpernickel project includes `ImagePixelIterators`.

## Scaling

I override `getScaledInstance` to use the `Scaling` classes. (There's a whole separate wiki on the `Scaling` class.) In my opinion this makes the `getScaledInstance` method usable again.

## Construction / Conversion

You can easily convert an existing `BufferedImage` into a `QBufferedImage` by calling:
```
BufferedImage bi = [..];
QBufferedImage qbi = new QBufferedImage(bi);
```

This is technically a unique object, but it points to the same underlying raster and color model so it's fast.