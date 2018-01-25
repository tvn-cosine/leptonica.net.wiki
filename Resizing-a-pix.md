### Clipping region out of a pix

```c#
string inputFile = "./test.jpg";
int x = 45;
int y = 30;
int width = 300;
int height = 200;

Pix pix = Pix.Read(inputFile); 
Box box = BoxBasic.boxCreate(x, y, width, height);
Box pboxc = BoxBasic.boxCreate(0, 0, 0, 0);
Pix clipping = Pix5.pixClipRectangle(pix, box, ref pboxc);

pix.Dispose();
clipping.Dispose();
```

### Resizing a pix to match

```c#
string inputFile = "./test.jpg";
int width = 300;
int height = 200;

Pix pix = Pix.Read(inputFile); 
Pix resized = Pix5.pixResizeToMatch(pix, null, width, height);

pix.Dispose();
resized.Dispose();
```