# How to use leptonica.net api.

### Installing leptonica.net
1. Download nuget from [leptonica.net](https://www.nuget.org/packages/leptonica.net/)
2. Ensure the dll's are set to CopyToOutputDirectory as below
![Set to include](https://github.com/tvn-cosine/leptonica.net/blob/master/wiki/includeFiles.png)

## |!NOTE!|
Leptonica functions are implemented as c# extension methods. I.e.  If you require a method that were located in the Pix5.c file on original C library, you need to class static Pix5 or use extension.
```c#
string inputFile = "./test.jpg";
int width = 300;
int height = 200;

Pix pix = Pix.Read(inputFile);  
Pix resized = Pix5.pixResizeToMatch(pix, null, width, height); // <- Normal static call
// or
pix.pixResizeToMatch(null, width, height); // <- Methods implemented as extension methods
pix.Dispose();
resized.Dispose();
```
This is to keep similarity between how the C files are organized and this wrapper.
Please use this source repository to understand the layout.
[https://github.com/DanBloomberg/leptonica/tree/master/src](https://github.com/DanBloomberg/leptonica/tree/master/src)

## To understand how the Leptonica api works visit these links:

[http://www.leptonica.com/](http://www.leptonica.com/)

[https://github.com/tvn-cosine/leptonica.net/wiki/Creating-a-pix-object-from-image-on-stored-on-disk](https://github.com/tvn-cosine/leptonica.net/wiki/Creating-a-pix-object-from-image-on-stored-on-disk)