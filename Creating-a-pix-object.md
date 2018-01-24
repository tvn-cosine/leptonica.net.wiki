## How to create an instance of the TessBaseAPI
1. ### Example 1 

```c#
string inputFile = "./test.jpg";

Pix pix = Pix.Read(inputFile);

int width = pix.Width;
int height = pix.Height;
int xResolution = pix.XRes;
int yResolution = pix.YRes;

pix.Dispose();
```