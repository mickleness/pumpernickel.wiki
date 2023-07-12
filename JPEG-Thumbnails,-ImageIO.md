This page discusses how to use the <a href="https://github.com/mickleness/pumpernickel/blob/master/src/main/java/com/pump/image/jpeg/JPEGMetaData.java">`JPEGMetaData`</a> and related classes to identify thumbnails and other metadata embedded in JPEG files.

This page is exclusively interested in JPEG files that contain an embedded thumbnail image. This is an optional property, and not all JPEG files contain an embedded thumbnail. (And it is technically possible (if unlikely) that a JPEG image may contain *multiple* embedded thumbnails.)

# ImageIO

The `ImageIO` architecture includes a very explicit call to retrieve embedded thumbnails, but unfortunately it doesn't work using the default JDK installation. (If I recall correctly: it is possible to install supplemental jars (JAI?) that support JPEG thumbnails, though.)

In theory this method should retrieve a thumbnail:

```
public BufferedImage getJPEGThumbnail(URL jpegFile) {
    Iterator iterator = ImageIO.getImageReadersBySuffix("jpeg");
    while(iterator.hasNext()) {
        ImageReader reader = (ImageReader) iterator.next();
        try {
            reader.setInput( ImageIO.createImageInputStream(jpegFile.openStream()) );
            if (reader.getNumThumbnails(0) > 0) {
                BufferedImage thumbnail = reader.readThumbnail(0, 0);
                if (thumbnail != null)
                    return thumbnail;
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
    return null;
}
```

But in practice: this returns `null`, even if the JPEG file has an embedded thumbnail.

# JPEGMetaData

The <a href="https://github.com/mickleness/pumpernickel/blob/master/src/main/java/com/pump/image/jpeg/JPEGMetaData.java">`JPEGMetaData`</a> class is capable retrieving thumbnails. Also you can call the following method to configure `ImageIO` so the `getThumbnail(URL)` method above works correctly:
```
JPEGMetaData.installImageIOReader();
```

It also supports a few other pieces of misc metadata, but since I haven't had a real-world use case for those: that feature is probably generally under-developed. (If you can describe a use case to me I may be able to address it?)

## Implementation

The <a href="https://docs.fileformat.com/image/jpeg/">JPEG file</a> is just a series of segments, where each segment starts with a unique marker ID. Some segments contain metadata, including key/value properties or thumbnails. The `JPEGMetaData` class doesn't parse any pixel data itself. It only sniffs around existing segments and gently repackages data to form new mini-JPEG files. Then it passes those new mini-JPEG files back into the existing `ImageIO` classes to parse. It's disappointing that `ImageIO` doesn't do this automatically, because it probably wouldn't be a very big lift. (In my codebase: the jpeg classes are probably around 1,500 lines of code. But a lot of that would probably become redundant if I could leverage existing `sun.*` classes.)

The `JPEGMetaData` class has a few static methods to identify specific properties (like the largest embedded thumbnail, or the image dimensions). If you want more granular control, you can also define your own <a href="https://github.com/mickleness/pumpernickel/blob/master/src/main/java/com/pump/image/jpeg/JPEGMetaDataListener.java">`JPEGMetaDataListener`</a>. This will let you decide which (if any) thumbnails to instantiate, or it can let you easily look for specific incoming properties.