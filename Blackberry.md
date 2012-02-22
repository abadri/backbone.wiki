Blackberry is supposed to close its java platform, that is very sad news for dedicated BB java developer.

anyway, i will write down some information which i have experienced.

1) Read Bitmap to byte,
Blackberry is not easy to read bitmap to byte, however, that is workaround via blackberry API.

Let us see: first creating Bitmap.getBitmapRespource(String name);

and then use PNGEncodedImage or JPEGEncodedImage,

PNGEncodedIamge.encode(Bitmap)..and vola, PNGEncodedImage.getData...is that easy?

for sure, the format has been changed...
