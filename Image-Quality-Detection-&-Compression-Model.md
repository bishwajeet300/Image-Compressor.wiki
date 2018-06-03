# Image Quality Detection & Compression Model

## Use-Case:
* Detect blurred images and prompt user of the same.
* Resize and compress images if they exceed a predefined size limit.

## Blur Detection Algorithm
Identification of blurred images primarily involves detection of blurred edges of the objects present within the image. Edge Detection includes a variety of mathematical methods that aim at identifying points in a digital image in which the image brightness changes sharply or, more formally, has discontinuities. This can be accomplished by implementing a Laplacian Edge Detector. The Laplacian of an image highlights regions of rapid intensity change and is therefore often used for edge detection. The Laplacian(x,y) for an image with pixel intensity values I(x,y) can be calculated with the following expression.
![](https://cdn-images-1.medium.com/max/1600/1*8r34F915B05KnukDJkN98Q.png)

## Detailed Explanation & Implementation
As the use-case requires, implementation begins with the detection of blurred images using OpenCV, one of the powerful, platform independent, open-source computer vision and machine learning software library. Steps involved are as follows:

* Get decoded Bitmap [B~Original] for the original image with dithering enabled and preferred configuration as ARGB_8888. In ARGB_8888, each pixel is stored on 4 bytes. Each channel (RGB and Alpha) is stored with 8-bit precision. This configuration is very flexible and offers the best quality results.
* Represent the above bitmap in an n-dimensional dense numerical single-channel or multi-channel array [M~ORIGINAL]. OpenCV provides a matrix class Mat() for this purpose. This matrix would find multiple uses later.
* Extract a Gray-Scaled image of O~ORIGINAL and store it in a matrix [M~GRAYSCALE].
* Using B~ORIGINAL, create another matrix [M~OUTPUT] and convert it into an 8-bit gray-scale matrix [M~GRAYSCALE+OUTPUT].
* Calculate Laplacian of M~GRAYSCALE and save output in M~GRAYSCALE+OUTPUT with depth constant as CV_8U (» 0).
* Using M~GRAYSCALE+OUTPUT create 8-bit gray-scale matrix [M~8-BIT~GRAYSCALE+OUTPUT].
* Finally, convert matrix M~8-BIT~GRAYSCALE+OUTPUT into a Bitmap [B~OUTPUT] with ARGB_8888 configuration.
* Get all the pixels present in B~OUTPUT and store it in an integer array.
* Create two integer constants, namely, OVERLAP~MAX (= 256 * 256 * 256) and SOGLIA (= 6118750). OVERLAP~MAX denotes the maximum overlapping of colours that can occur, whereas SOGLIA denotes the threshold overlapping value.
* Iterate through all the pixels and verify if pixel value exceeds OVERLAP~MAX. If they do, then update OVERLAP~MAX with pixel value.
* Compare final OVERLAP~MAX with SOGLIA. If OVERLAP~MAX exceeds SOGLIA then the original image B~ORIGINAL is not blurred else B~ORIGINAL is blurred.

Once the blurriness of the image has been determined, user is prompted to capture a better-quality image or to continue with the blurred one. Post this decision making, the next vital process is of Image Resizing & Compression.

## Image Resizing & Compression Algorithm
High end mobile devices can take great pictures. But great also means large memory consumption, and sometimes, depending upon the use-case, there is a need to resize a large image. Whereas with low end devices, image quality might not be up to a certain threshold size.

Before moving forward with resizing, one must identify the optimal threshold image size which would be acceptable for one’s use-case. We have kept the threshold image size as 1795 pixels x 1287 pixels. Steps involved in resizing are as follows:

* Get decoded Bitmap [B~ORIGINAL] for the original image with inJustDecodeBounds is set to true. inJustDecodeBounds, when set to true, allows the caller to query the bitmap without having to allocate the memory for its pixels.
* Determine whether the image is in landscape or portrait mode:
![](https://cdn-images-1.medium.com/max/1600/1*hkHhUpBKTcGLMikahktkIA.png)
![](https://cdn-images-1.medium.com/max/1600/1*i5Df1zxKvQhcPllwrRVb2A.png)
* If Width^ORIGINAL < Width~MAX, or if Heigth~ORIGINAL < Height~MAX then scaling should not be allowed and flow is stopped, else we proceed to next step.
* Calculate original image’s [B~ORIGINAL] Aspect Ratio [R~ORIGINAL]
![](https://cdn-images-1.medium.com/max/1600/1*waT1LCDjkGtAUiUNn9SVGA.png)
* Calculate original height [Height~ORIGINAL] to maximum height [Height~MAX] ratio [R~HEIGHT]
![](https://cdn-images-1.medium.com/max/1600/1*OyPxsSRRe9eo2OzZTHdLtA.png)
* Calculate original width [Width~ORIGINAL] to maximum width [Width~MAX] ratio [R~WIDTH]
![](https://cdn-images-1.medium.com/max/1600/1*L6GmXqc7X8icDFsxDxGKHQ.png)
* If R~HEIGHT > R~WIDTH, it implies that rate at which width changes is lower than that for height.
![](https://cdn-images-1.medium.com/max/1600/1*ekX6c2BMrvt5r6L6IiuM6A.png)
* Else if, R~HEIGHT < R~WIDTH, it implies that rate at which height changes is lower than that for width.
![](https://cdn-images-1.medium.com/max/1600/1*oznJohMyevFAFlcbzuVH9Q.png)
* Once Height~SCALED and Width~SCALED are obtained we proceed with creating a scaled Bitmap with ARGB_8888 configuration and with following bitmap factory options.
i) inSampleSize — Allows to load a scaled down version of the original image.

ii) inJustDecodeBounds — Set to false to load the actual bitmap.

iii) inPurgeable — Allows to claim the bitmap memory if it runs low on memory.

iv) inInputShareable — Determines whether the bitmap can share a reference to the input data or if it must make a deep copy.

v) inTempStorage — Temp storage to use for decoding. Suggested is 16K or so.

* Create an identity matrix and set it to scale by 1 (as scaling has already been done) and with a pivot point at the image centre. The pivot point is the co-ordinate that should remain unchanged by the specified transformation.
* Draw scaled bitmap along with identity matrix for verifying image orientation and applying rotation if required. Keep bilinear sampling on scaled bitmaps enabled. Retrieve a scaled, oriented bitmap at the end. Re-drawing bitmap on canvas removes most of metadata that was initially attached to the original image.
* Finally, save the image in JPG format, 24 bit/pixel density, 0.75 aspect ratio and 100% quality factor. You can play with quality factor to optimise your output.