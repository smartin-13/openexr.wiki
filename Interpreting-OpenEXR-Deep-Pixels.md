Florian Kainz, Industrial Light & Magic

Updated January 28, 2020

Overview 
========

Starting with version 2.0, the OpenEXR image file format supports deep
images. In a regular, or flat image, every pixel stores at most one
value per channel. In contrast, each pixel in a deep image can store an
arbitrary number of values or samples per channel. Each of those samples
is associated with a depth, or distance from the viewer. Together with
the two-dimensional pixel raster, the samples at different depths form a
three-dimensional data set.

The open-source OpenEXR file I/O library defines the file format for
deep images, and it provides convenient methods for reading and writing
deep image files. However, the library does not define how deep images
are meant to be interpreted. In order to encourage compatibility among
application programs and image processing libraries, this document
describes a standard way to represent point and volume samples in deep
images, and it defines basic compositing operations such as merging two
deep images or converting a deep image into a flat image.

Contents [contents]
========

[Overview 1](#overview)

[Definitions 3](#definitions)

[Flat and Deep Images, Samples 3](#flat-and-deep-images-samples)

[Channel Names and Layers 3](#channel-names-and-layers)

[Alpha, Color, Depth and Auxiliary Channels
4](#alpha-color-depth-and-auxiliary-channels)

[Required Depth Channels 4](#required-depth-channels)

[Sample Locations, Point and Volume Samples
4](#sample-locations-point-and-volume-samples)

[Required Alpha Channels 5](#required-alpha-channels)

[Sorted, Non-Overlapping and Tidy Images
5](#sorted-non-overlapping-and-tidy-images)

[Alpha and Color as Functions of Depth
6](#alpha-and-color-as-functions-of-depth)

[One Sample 6](#one-sample)

[Whole Pixel 8](#whole-pixel)

[Some Basic Deep Image Operations 9](#_Toc370462568)

[Splitting a Volume Sample 9](#splitting-a-volume-sample)

[Merging Overlapping Samples 10](#merging-overlapping-samples)

[Making an Image Tidy 11](#_Toc370462571)

[Merging two Images 12](#merging-two-images)

[Flattening an Image 12](#flattening-an-image)

[Opaque Volume Samples 12](#_Toc367720045)

[Appendix: C++ Code 14](#appendix-c-code)

[Splitting a Volume Sample 14](#splitting-a-volume-sample-1)

[Merging two Overlapping Samples 15](#merging-two-overlapping-samples)

Definitions
===========

Flat and Deep Images, Samples 
-----------------------------

For a single-part OpenEXR file an ***image*** is the set of all channels
in the file. For a multi-part file an image is the set of all channels
in the same part of the file.

A ***flat image*** has at most one stored value or ***sample*** per
pixel per channel. The most common case is an RGB image, which contains
three channels, and every pixel has exactly one *R*, one *G* and one *B*
sample. Some channels in a flat image may be sub-sampled, as is the case
with luminance-chroma images, where the luminance channel has a sample
at every pixel, but the chroma channels have samples only at every
second pixel of every second scan line.

A ***deep image*** can store an unlimited number of samples per pixel,
and each of those samples is associated with a depth, or distance from
the viewer.

A pixel at pixel space location *(x,y)* in a deep image has *n(x,y)*
samples in each channel. The number of samples varies from pixel to
pixel, and any non-negative number of samples, including zero, is
allowed. However, all channels in a single pixel have the same number of
samples.

The samples in each channel are numbered from *0* to *n(x,y) - 1*, and
the expression *![S_{i}(c,x,y)](https://render.githubusercontent.com/render/math?math=S_%7Bi%7D(c%2Cx%2Cy))* refers to sample number *i* in channel *c*
of the pixel at location *(x,y)*.

In the following we will for the most part discuss a single pixel. For
readability we will omit the coordinates of the pixel; expressions such
as *n* and *![S_{i}(c)](https://render.githubusercontent.com/render/math?math=S_%7Bi%7D(c))* are to be understood as *n(x,y)* and
*![S_{i}(c,x,y)](https://render.githubusercontent.com/render/math?math=S_%7Bi%7D(c%2Cx%2Cy))* respectively.

Channel Names and Layers 
------------------------

The channels in an image have names that serve two purposes: specifying
the intended interpretation of each channel, and grouping the channels
into layers.

If a channel name contains one or more periods, then the part of the
channel name that follows the last period is the ***base name***. If a
channel name contains no periods, then the entire channel name is the
base name.

\[Examples: the base name of channel *R* is *R*; the base name of
channel *L1.L2.R* is *R*.\]

If a channel name contains one or more periods, then the part of the
channel name before the last period is the channel's ***layer name***.
If a channel name contains no periods, then the layer name is an empty
string.

\[Examples: the layer name of channel *R* is the empty string; the layer
name of channel *L1.L2.R* is *L1.L2*.\]

The set of all channels in an image that share the same layer name is
called a ***layer***.

The set of all channels in an image whose layer name is the empty string
is called the ***base layer***.

If the name of one layer is a prefix of the name of another layer, then
the first layer ***encloses*** the second layer, and the second layer
***is nested in*** the first layer. Since the empty string is a prefix
of any other string, the base layer encloses all other layers.

A layer ***directly encloses*** a second layer if there is no third
layer that is nested in the first layer and encloses the second layer.

\[Examples: layer *L1* encloses layers *L1.L2* and *L1.L2.L3*. Layer L1
directly encloses layer *L1.L2*, but *L1* does not directly enclose
*L1.L2.L3*.\]

Alpha, Color, Depth and Auxiliary Channels 
------------------------------------------

A channel whose base name is *A*, *AR*, *AG* or
*AB* is an ***alpha channel***. All samples must be greater than
or equal to zero, and less than or equal to one.

A channel whose base name is *R*, *G*, *B*, or *Y* is a ***color
channel***.

A channel whose full name is *Z* or *ZBack*, is a ***depth
channel***. All samples in a depth channel must be greater than or equal
to zero.

A channel that is not an alpha, color or depth channel is an
***auxiliary channel***.

Required Depth Channels
-----------------------

The base layer of a deep image must include a depth channel that is
called *Z*.

The base layer of a deep image may include a depth channel called
*ZBack*. If the base layer does not include one, then a
*ZBack* channel can be generated by copying the *Z* channel.

Layers other than the base layer may include channels called *Z* or
*ZBack*, but those channels are auxiliary channels and do not
determine the positions of any samples in the image.

Sample Locations, Point and Volume Samples
------------------------------------------

The depth samples *![S_{i}(Z)](https://render.githubusercontent.com/render/math?math=S_%7Bi%7D(Z))* and *![S_{i}(ZBack)](https://render.githubusercontent.com/render/math?math=S_%7Bi%7D(ZBack))* determine
the positions of the front and the back of sample number *i* in all
other channels in the same pixel.

If *![S_{i}(Z)](https://render.githubusercontent.com/render/math?math=S_%7Bi%7D(Z)) ![\geq S_{i} (ZBack)](https://render.githubusercontent.com/render/math?math=%5Cgeq%20S_%7Bi%7D%20(ZBack))*, then
sample number *i* in all other channels covers the single depth value
*z = ![S_{i}(Z)](https://render.githubusercontent.com/render/math?math=S_%7Bi%7D(Z))*, where *z* is the distance of the sample
from the viewer. Sample number *i* is called a ***point sample***.

If *![S_{i}(Z)](https://render.githubusercontent.com/render/math?math=S_%7Bi%7D(Z)) < ![S_{i}( ZBack)](https://render.githubusercontent.com/render/math?math=S_%7Bi%7D(%20ZBack))*, then
sample number *i* in all other channels covers the half open interval
*![S_{i}( Z) \leq z](https://render.githubusercontent.com/render/math?math=S_%7Bi%7D(%20Z)%20%5Cleq%20z) < ![S_{i}( ZBack)](https://render.githubusercontent.com/render/math?math=S_%7Bi%7D(%20ZBack))*.
Sample number *i* is called a ***volume sample***.
*![S_{i}( Z )](https://render.githubusercontent.com/render/math?math=S_%7Bi%7D(%20Z%20))* is the sample’s ***front***
and*![S_{i}( ZBack)](https://render.githubusercontent.com/render/math?math=S_%7Bi%7D(%20ZBack))* is the sample’s ***back***.

Point samples are used to represent the intersections of surfaces with a
pixel. A surface intersects a pixel at a well-defined distance from the
viewer, but the surface has zero thickness. Volume samples are used to
represent the intersections of volumes with a pixel.

Required Alpha Channels
-----------------------

Every color or auxiliary channel in a deep image must have an
***associated alpha channel***.

The associated alpha channel for a given color or auxiliary channel,
*c*, is found by looking for a ***matching*** alpha channel (see below),
first in the layer that contains *c*, then in the directly enclosing
layer, then in the layer that directly encloses that layer, and so on,
until the base layer is reached. The first matching alpha channel found
this way becomes the alpha channel that is associated with *c*.

Each color our auxiliary channel matches an alpha channel, as shown in
the following table:

| Color or auxiliary channel base name | Matching alpha channel base name        |
|--------------------------------------|-----------------------------------------|
|                                      |                                         |
| *R*                                  | *AR* if it exists, otherwise *A* |
| *G*                                  | *AG* if it exists, otherwise *A* |
| *B*                                  | *AB* if it exists, otherwise *A* |
| *Y*                                  | *A*                                     |
| (any auxiliary channel)              | *A*                                     |

\[Example: The following table shows the list of channels in a deep
image, and the associated alpha channel for each color or auxiliary
channel.

| Channel name | Associated alpha channel |
|--------------|--------------------------|
|              |                          |
| *A*          |                          |
| *AR*  |                          |
| *AG*  |                          |
| *R*          | *AR*              |
| *Z*          |                          |
| *L1.A*       |                          |
| *L1.AR*      |                          |
| *L1.R*       | *L1.AR*                  |
| *L1.G*       | *L1.A*                   |
| *L1.L2.G*    | *L1.A*                   |

\]

Sorted, Non-Overlapping and Tidy Images
---------------------------------------

The samples in a pixel may or may not be sorted according to depth, and
the sample depths or depth ranges may or may not overlap each other.

A pixel in a deep image is ***sorted*** if for every *i* and *j* with
*i* \< *j*,

*![S_{i}( Z ) < \ S_{j}( Z)\text{\ \ }\text{or}\ ( S_{i}( Z ) = S_{j}( Z)\ \text{and}\ S_{i}( ZBack) \leq S_{j}( ZBack ))](https://render.githubusercontent.com/render/math?math=S_%7Bi%7D(%20Z%20)%20%3C%20%5C%20S_%7Bj%7D(%20Z)%5Ctext%7B%5C%20%5C%20%7D%5Ctext%7Bor%7D%5C%20(%20S_%7Bi%7D(%20Z%20)%20%3D%20S_%7Bj%7D(%20Z)%5C%20%5Ctext%7Band%7D%5C%20S_%7Bi%7D(%20ZBack)%20%5Cleq%20S_%7Bj%7D(%20ZBack%20)))*.

A pixel in a deep image is ***non-overlapping*** if for every *i* and
*j* with *![i \neq j](https://render.githubusercontent.com/render/math?math=i%20%5Cneq%20j)*,

*![( S_{i}( Z ) < \ S_{j}( Z )\text{\ and\ }S_{i}( ZBack) \leq \ S_{j}( Z ) )\ \text{or\ }( S_{j}( Z ) < \ S_{i}( Z )\text{\ and\ }S_{j}( ZBack ) \leq \ S_{i}( Z ) )\ \text{or}](https://render.githubusercontent.com/render/math?math=(%20S_%7Bi%7D(%20Z%20)%20%3C%20%5C%20S_%7Bj%7D(%20Z%20)%5Ctext%7B%5C%20and%5C%20%7DS_%7Bi%7D(%20ZBack)%20%5Cleq%20%5C%20S_%7Bj%7D(%20Z%20)%20)%5C%20%5Ctext%7Bor%5C%20%7D(%20S_%7Bj%7D(%20Z%20)%20%3C%20%5C%20S_%7Bi%7D(%20Z%20)%5Ctext%7B%5C%20and%5C%20%7DS_%7Bj%7D(%20ZBack%20)%20%5Cleq%20%5C%20S_%7Bi%7D(%20Z%20)%20)%5C%20%5Ctext%7Bor%7D)*

![( S_{i}( Z ) = \ S_{j}( Z )\text{\ and\ }S_{i}( ZBack) \leq \ S_{i}( Z )\text{\ and\ }S_{j}( ZBack ) > \ S_{j}( Z ) )\text{\ or}](https://render.githubusercontent.com/render/math?math=(%20S_%7Bi%7D(%20Z%20)%20%3D%20%5C%20S_%7Bj%7D(%20Z%20)%5Ctext%7B%5C%20and%5C%20%7DS_%7Bi%7D(%20ZBack)%20%5Cleq%20%5C%20S_%7Bi%7D(%20Z%20)%5Ctext%7B%5C%20and%5C%20%7DS_%7Bj%7D(%20ZBack%20)%20%3E%20%5C%20S_%7Bj%7D(%20Z%20)%20)%5Ctext%7B%5C%20or%7D)

![( S_{j}( Z ) = \ S_{i}( Z )\text{\ and\ }S_{j}( ZBack ) \leq \ S_{j}( Z )\text{\ and\ }S_{i}( ZBack) > \ S_{i}( Z ) )\text{.\ \ \ \ \ }](https://render.githubusercontent.com/render/math?math=(%20S_%7Bj%7D(%20Z%20)%20%3D%20%5C%20S_%7Bi%7D(%20Z%20)%5Ctext%7B%5C%20and%5C%20%7DS_%7Bj%7D(%20ZBack%20)%20%5Cleq%20%5C%20S_%7Bj%7D(%20Z%20)%5Ctext%7B%5C%20and%5C%20%7DS_%7Bi%7D(%20ZBack)%20%3E%20%5C%20S_%7Bi%7D(%20Z%20)%20)%5Ctext%7B.%5C%20%5C%20%5C%20%5C%20%5C%20%7D)

A pixel in a deep image is ***tidy*** if it is sorted and
non-overlapping.

A deep image is sorted if all of its pixels are sorted; it is
non-overlapping if all of its pixels are non-overlapping; and it is tidy
if all of its pixels are tidy.

The images stored in an OpenEXR file are not required to be tidy. Some
deep image processing operations, for example, flattening a deep image,
require tidy input images. However, making an image tidy loses
information, and some kinds of data cannot be represented with tidy
images, for example, object identifiers or motion vectors for volume
objects that pass through each other.

Some application programs that read deep images can run more efficiently
with tidy images. For example, in a 3D renderer that uses deep images as
shadow maps, shadow lookups are faster if the samples in each pixel are
sorted and non-overlapping.

Application programs that write deep OpenEXR files can add a
deepImageState attribute to the header to let file readers know if the
pixels in the image are tidy or not. The attribute is of type
DeepImageState, and can have the following values:

| Value            | Interpretation                                        |
|------------------|-------------------------------------------------------|
|                  |                                                       |
| MESSY            | Samples may not be sorted, and overlaps are possible. |
| SORTED           | Samples are sorted, but overlaps are possible.        |
| NON\_OVERLAPPING | Samples do not overlap, but may not be sorted.        |
| TIDY             | Samples are sorted and do not overlap.                |

If the header does not contain a deepImageState attribute, then file
readers should assume that the image is MESSY. The OpenEXR file I/O
library does not verify that the samples in the pixels are consistent
with the deepImageState attribute. Application software that handles
deep images may assume that the attribute value is valid, as long as the
software will not crash or lock up if any pixels are inconsistent with
the deepImageState.

Alpha and Color as Functions of Depth
=====================================

Given a color channel, *c*, and its associated alpha channel, *![\alpha](https://render.githubusercontent.com/render/math?math=%5Calpha)*,
the samples *![S_{i}( c ), S_{i}( \alpha ), S_{i}( Z )](https://render.githubusercontent.com/render/math?math=S_%7Bi%7D(%20c%20)%2C%20S_%7Bi%7D(%20%5Calpha%20)%2C%20S_%7Bi%7D(%20Z%20))* and *![S_{i}( ZBack)](https://render.githubusercontent.com/render/math?math=S_%7Bi%7D(%20ZBack))* together
represent the intersection of an object with a pixel. The color of the
object is *![S_{i}\( c )](https://render.githubusercontent.com/render/math?math=S_%7Bi%7D%5C(%20c%20))*, its opacity is
*![S_{i}( \alpha)](https://render.githubusercontent.com/render/math?math=S_%7Bi%7D(%20%5Calpha))*, and the distances of its front and back
from the viewer are indicated by *![S_{i}( Z )](https://render.githubusercontent.com/render/math?math=S_%7Bi%7D(%20Z%20))* and
*![S_{i}( ZBack)](https://render.githubusercontent.com/render/math?math=S_%7Bi%7D(%20ZBack))* respectively.

One Sample
----------

We now define two functions, *![z \longmapsto \alpha_{i}(z)](https://render.githubusercontent.com/render/math?math=z%20%5Clongmapsto%20%5Calpha_%7Bi%7D(z))*, and
*![z \longmapsto c_{i}(z)](https://render.githubusercontent.com/render/math?math=z%20%5Clongmapsto%20c_%7Bi%7D(z))*, that represent the opacity and color of the
part of the object whose distance from the viewer is no more than *z*.
In other words, we divide the object into two parts by splitting it at
distance *z*; *![\alpha_{i}(z)](https://render.githubusercontent.com/render/math?math=%5Calpha_%7Bi%7D(z))* and 
*![c_{i}(z)](https://render.githubusercontent.com/render/math?math=c_%7Bi%7D(z))* are the opacity and color
of the part that is closer to the viewer.

For a point sample, *![\alpha_{i}(z)](https://render.githubusercontent.com/render/math?math=%5Calpha_%7Bi%7D(z))* and 
*![c_{i}(z)](https://render.githubusercontent.com/render/math?math=c_%7Bi%7D(z))* are step functions:

![\alpha_{i}( z ) = \{ \begin{matrix} 0, & z < \ S_{i}(Z) \\ S_{i}( \alpha ), & z \geq \ S_{i}(Z) \\ \end{matrix} .\ ](https://render.githubusercontent.com/render/math?math=%5Calpha_%7Bi%7D(%20z%20)%20%3D%20%5C%7B%20%5Cbegin%7Bmatrix%7D%200%2C%20%26%20z%20%3C%20%5C%20S_%7Bi%7D(Z)%20%5C%5C%20S_%7Bi%7D(%20%5Calpha%20)%2C%20%26%20z%20%5Cgeq%20%5C%20S_%7Bi%7D(Z)%20%5C%5C%20%5Cend%7Bmatrix%7D%20%5C%20)

<p align="center">
<img src="https://render.githubusercontent.com/render/math?math=c_%7Bi%7D(%20z%20)%20%3D%20%5C%7B%20%5Cbegin%7Bmatrix%7D%200%2C%20%26%20z%20%3C%20%5C%20S_%7Bi%7D(Z)%20%5C%5C%20S_%7Bi%7D(%20c%20)%2C%20%26%20z%20%5Cgeq%20%5C%20S_%7Bi%7D(Z)%20%5C%5C%20%5Cend%7Bmatrix%7D%20%5C%20">
</p>

[[https://github.com/smartin-13/openexr/blob/master/docs/documentation/images/Interpreting_OpenEXR_Deep_Pixels_graph1.png]]


For a volume sample, we define a helper function *x(z)* that consists of
two constant segments and a linear ramp:

![x( z ) = {\begin{matrix} 0, & z \leq S_{i}( Z ) \\ \frac{z - S_{i}(Z)}{S_{i}( ZBack) - S_{i}(Z)}, & S_{i}( Z ) < z < S_{i}(ZBack) \\ 1 , & z \geq S_{i} (ZBack)\end{matrix}}](https://render.githubusercontent.com/render/math?math=x(%20z%20)%20%3D%20%7B%5Cbegin%7Bmatrix%7D%200%2C%20%26%20z%20%5Cleq%20S_%7Bi%7D(%20Z%20)%20%5C%5C%20%5Cfrac%7Bz%20-%20S_%7Bi%7D(Z)%7D%7BS_%7Bi%7D(%20ZBack)%20-%20S_%7Bi%7D(Z)%7D%2C%20%26%20S_%7Bi%7D(%20Z%20)%20%3C%20z%20%3C%20S_%7Bi%7D(ZBack)%20%5C%5C%201%20%2C%20%26%20z%20%5Cgeq%20S_%7Bi%7D%20(ZBack)%5Cend%7Bmatrix%7D%7D)

[[https://github.com/smartin-13/openexr/blob/master/docs/documentation/images/Interpreting_OpenEXR_Deep_Pixels_graph2.png]]


With this helper function, *![\alpha_{i}(z)](https://render.githubusercontent.com/render/math?math=%5Calpha_%7Bi%7D(z))* and 
*![c_{i}(z)](https://render.githubusercontent.com/render/math?math=c_%7Bi%7D(z))* are defined as
follows:

![\alpha_{i}\left( z \right) = 1 - \left( 1 - S_{i}\left( \alpha \right) \right)^{x(z)}](https://render.githubusercontent.com/render/math?math=%5Calpha_%7Bi%7D%5Cleft(%20z%20%5Cright)%20%3D%201%20-%20%5Cleft(%201%20-%20S_%7Bi%7D%5Cleft(%20%5Calpha%20%5Cright)%20%5Cright)%5E%7Bx(z)%7D)

![c_{i}( z ) = \{ \begin{matrix} S_{i}( c ) \bullet \frac{\alpha_{i}( z )}{S_{i}( \alpha )}, & S_{i}( \alpha ) > 0 \\ S_{i}( c ) \bullet x( z ), & S_{i}( \alpha ) = 0 \\ \end{matrix}](https://render.githubusercontent.com/render/math?math=c_%7Bi%7D(%20z%20)%20%3D%20%5C%7B%20%5Cbegin%7Bmatrix%7D%20S_%7Bi%7D(%20c%20)%20%5Cbullet%20%5Cfrac%7B%5Calpha_%7Bi%7D(%20z%20)%7D%7BS_%7Bi%7D(%20%5Calpha%20)%7D%2C%20%26%20S_%7Bi%7D(%20%5Calpha%20)%20%3E%200%20%5C%5C%20S_%7Bi%7D(%20c%20)%20%5Cbullet%20x(%20z%20)%2C%20%26%20S_%7Bi%7D(%20%5Calpha%20)%20%3D%200%20%5C%5C%20%5Cend%7Bmatrix%7D)

Note that the second case in the definition of ![c_{i}( z)](https://render.githubusercontent.com/render/math?math=c_%7Bi%7D(%20z))
is the limit of the first case as ![S_{i}( \alpha)](https://render.githubusercontent.com/render/math?math=S_%7Bi%7D(%20%5Calpha))
approaches zero.

The figure below shows an example of ![\alpha_{i}( z)](https://render.githubusercontent.com/render/math?math=%5Calpha_%7Bi%7D(%20z)) and
![c_{i}( z)](https://render.githubusercontent.com/render/math?math=c_%7Bi%7D(%20z)) for a volume sample. Alpha and color are zero up
to *Z*, increase gradually between *Z* and *ZBack*, and then
remain constant.

[[https://github.com/smartin-13/openexr/blob/master/docs/documentation/images/Interpreting_OpenEXR_Deep_Pixels_graph3.png]]


Whole Pixel
-----------

If a pixel is tidy, then we can define two functions,
![z \longmapsto A(z)](https://render.githubusercontent.com/render/math?math=z%20%5Clongmapsto%20A(z)), and 
![z \longmapsto C(z)](https://render.githubusercontent.com/render/math?math=z%20%5Clongmapsto%20C(z)), that represent the total
opacity and color of all objects whose distance from the viewer is no
more than *z*: if the distance *z* is inside a volume object, we split
the object at *z*. Then we use “over” operations to composite all
objects that are no further away than *z*.

Given a foreground object with opacity ![\alpha_{f}](https://render.githubusercontent.com/render/math?math=%5Calpha_%7Bf%7D)
and color ![c_{f}](https://render.githubusercontent.com/render/math?math=c_%7Bf%7D),
and a background object with opacity ![\alpha_{b}](https://render.githubusercontent.com/render/math?math=%5Calpha_%7Bb%7D) 
and color ![c_{b}](https://render.githubusercontent.com/render/math?math=c_%7Bb%7D), an
“over” operation computes the total opacity and color, ![\alpha](https://render.githubusercontent.com/render/math?math=%5Calpha) and *c*,
that result from placing the foreground object in front of the
background object:

![\alpha = \alpha_{f} + (1 - \alpha_{f}) \bullet \alpha_{b}](https://render.githubusercontent.com/render/math?math=%5Calpha%20%3D%20%5Calpha_%7Bf%7D%20%2B%20(1%20-%20%5Calpha_%7Bf%7D)%20%5Cbullet%20%5Calpha_%7Bb%7D)

![c = c_{f} + (1 - \alpha_{f}) \bullet c_{b}](https://render.githubusercontent.com/render/math?math=c%20%3D%20c_%7Bf%7D%20%2B%20(1%20-%20%5Calpha_%7Bf%7D)%20%5Cbullet%20c_%7Bb%7D)
 
We define two sets of helper functions:

![A_{i}( z ) = { \begin{matrix} 0, & i < 0 \\ A_{i - 1}( S_{i}( Z ) ) + ( 1 - A_{i - 1}( S_{i}( Z ) ) ) \bullet \alpha_{i}( z ), & i \geq 0 \ \end{matrix}}](https://render.githubusercontent.com/render/math?math=A_%7Bi%7D(%20z%20)%20%3D%20%7B%20%5Cbegin%7Bmatrix%7D%200%2C%20%26%20i%20%3C%200%20%5C%5C%20A_%7Bi%20-%201%7D(%20S_%7Bi%7D(%20Z%20)%20)%20%2B%20(%201%20-%20A_%7Bi%20-%201%7D(%20S_%7Bi%7D(%20Z%20)%20)%20)%20%5Cbullet%20%5Calpha_%7Bi%7D(%20z%20)%2C%20%26%20i%20%5Cgeq%200%20%5C%20%5Cend%7Bmatrix%7D%7D)

![C_{i}( z ) = { \begin{matrix} 0, & i < 0 \\ C_{i - 1}( S_{i}( Z ) ) + ( 1 - A_{i - 1}( S_{i}( Z ) ) ) \bullet c_{i}( z ), & i \geq 0 \ \end{matrix}}](https://render.githubusercontent.com/render/math?math=C_%7Bi%7D(%20z%20)%20%3D%20%7B%20%5Cbegin%7Bmatrix%7D%200%2C%20%26%20i%20%3C%200%20%5C%5C%20C_%7Bi%20-%201%7D(%20S_%7Bi%7D(%20Z%20)%20)%20%2B%20(%201%20-%20A_%7Bi%20-%201%7D(%20S_%7Bi%7D(%20Z%20)%20)%20)%20%5Cbullet%20c_%7Bi%7D(%20z%20)%2C%20%26%20i%20%5Cgeq%200%20%5C%20%5Cend%7Bmatrix%7D%7D)

With these helper functions, ![A( z)](https://render.githubusercontent.com/render/math?math=A(%20z)) 
and ![C(z)](https://render.githubusercontent.com/render/math?math=C(z)) look like
this:

![A( z ) = { \begin{matrix} A_{- 1}( z ), & z < S_{0}(Z) \\ A_{i}( z ), & S_{i}( Z) \leq z < S_{i + 1}(Z) \\ A_{n - 1}( z ), & S_{n - 1}( Z ) \leq z \  \end{matrix}} ](https://render.githubusercontent.com/render/math?math=A(%20z%20)%20%3D%20%7B%20%5Cbegin%7Bmatrix%7D%20A_%7B-%201%7D(%20z%20)%2C%20%26%20z%20%3C%20S_%7B0%7D(Z)%20%5C%5C%20A_%7Bi%7D(%20z%20)%2C%20%26%20S_%7Bi%7D(%20Z)%20%5Cleq%20z%20%3C%20S_%7Bi%20%2B%201%7D(Z)%20%5C%5C%20A_%7Bn%20-%201%7D(%20z%20)%2C%20%26%20S_%7Bn%20-%201%7D(%20Z%20)%20%5Cleq%20z%20%5C%20%20%5Cend%7Bmatrix%7D%7D%20)

![C( z ) = { \begin{matrix} C_{- 1}( z ), & z < S_{0}(Z) \\ C_{i}( z ), & S_{i}( Z) \leq z < S_{i + 1}(Z) \\ C_{n - 1}( z ), & S_{n - 1}( Z ) \leq z \ \end{matrix}}](https://render.githubusercontent.com/render/math?math=C(%20z%20)%20%3D%20%7B%20%5Cbegin%7Bmatrix%7D%20C_%7B-%201%7D(%20z%20)%2C%20%26%20z%20%3C%20S_%7B0%7D(Z)%20%5C%5C%20C_%7Bi%7D(%20z%20)%2C%20%26%20S_%7Bi%7D(%20Z)%20%5Cleq%20z%20%3C%20S_%7Bi%20%2B%201%7D(Z)%20%5C%5C%20C_%7Bn%20-%201%7D(%20z%20)%2C%20%26%20S_%7Bn%20-%201%7D(%20Z%20)%20%5Cleq%20z%20%5C%20%5Cend%7Bmatrix%7D%7D)


The figure below shows an example of *A(z)* and *C(z)*. Sample number
*i* is a volume sample; its *ZBack* is greater than its *Z*.
Alpha and color increase gradually between *Z* and *ZBack* and
then remain constant. Sample number *i + 1*, whose *Z* and
*ZBack* are equal, is a point sample where alpha and color
discontinuously jump to a new value.

[[https://github.com/smartin-13/openexr/blob/master/docs/documentation/images/Interpreting_OpenEXR_Deep_Pixels_graph4.png]]


<span id="_Toc370462568" class="anchor"></span>

Basic Deep Image Operations
===========================

Given the definitions above, we can now construct a few basic deep image
processing operations.

Splitting a Volume Sample
-------------------------

Our first operation is splitting volume sample number *i* of a pixel at
a given depth, *z*, where*\ *

![S_{i}( Z )](https://render.githubusercontent.com/render/math?math=S_%7Bi%7D(%20Z%20)) < z < ![S_{i}( ZBack)](https://render.githubusercontent.com/render/math?math=S_%7Bi%7D(%20ZBack))

The operation replaces the original sample with two new samples. If the
first of those new samples is composited over the second one, then the
total opacity and color are the same as in the original sample.

For the depth channels, the new samples are:

| ![S_{i,new}( Z )=S_{i}( Z )](https://render.githubusercontent.com/render/math?math=S_%7Bi%2Cnew%7D%5Cleft%28%20Z%20%5Cright%29%20%3D%20%5C%20S_%7Bi%7D%28%20Z%20%29) | ![](https://render.githubusercontent.com/render/math?math=S_%7Bi%20%2B%201%2Cnew%7D%5Cleft%28%20Z%20%5Cright%29%20%3D%20%5C%20z)                                            |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ![S_{i,new}( ZBack ) = z](https://render.githubusercontent.com/render/math?math=S_%7Bi%2Cnew%7D%28%20ZBack%20%29%20%3D%20z)                                            | ![S_{i + 1,new}( ZBack ) = S_{i}( ZBack)](https://render.githubusercontent.com/render/math?math=S_%7Bi%20%2B%201%2Cnew%7D%28%20ZBack%20%29%20%3D%20S_%7Bi%7D%28%20ZBack%29) |


the new samples are:

| ![S_{i,new}( alpha ) = alpha_{i}(z)](https://render.githubusercontent.com/render/math?math=S_%7Bi%2Cnew%7D%28%20%5Calpha%20%29%20%3D%20%5Calpha_%7Bi%7D%28z%29) | ![S_{i + 1,new}( alpha ) = alpha_{i}(S_{i}( Z ))](https://render.githubusercontent.com/render/math?math=S_%7Bi%20%2B%201%2Cnew%7D%28%20%5Calpha%20%29%20%3D%20%5Calpha_%7Bi%7D%28%7BS_%7Bi%7D%28%20Z%20%29%20%2B%20S%7D_%7Bi%7D%28%20ZBack%29%20-%20z%29) |
|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ![S_{i,new}( c ) = c_{i}(z)](https://render.githubusercontent.com/render/math?math=S_%7Bi%2Cnew%7D%28%20c%20%29%20%3D%20c_%7Bi%7D%28z%29)                       |  ![S_{i + 1,new}( c ) = c_{i}({S_{i}( Z )})](https://render.githubusercontent.com/render/math?math=S_%7Bi%20%2B%201%2Cnew%7D%5Cleft%28%20c%20%5Cright%29%20%3D%20c_%7Bi%7D%28%20%7BS_%7Bi%7D%28%20Z%20%29%7D%20%2B%20%7BS%7D_%7Bi%7D%28%20ZBack%20%29%20-%20z%20%29)                                     |

If it is not done exactly right, splitting a sample can lead to large
rounding errors for the colors of the new samples when the opacity of
the original sample is very small. For C++ code that splits a volume
sample in a numerically stable way, see page 15 of this document.

Merging Overlapping Samples
---------------------------

In order to make a deep image tidy, we need a procedure for merging two
samples that perfectly overlap each other. Given two samples, *i* and
*j*, with

![S_{i}( Z )](https://render.githubusercontent.com/render/math?math=S_%7Bi%7D(%20Z%20)%3D%20%5C%20S_%7Bj%7D%5Cleft%28%20Z%20%5Cright%29)

and

![max(S{i}(Z),S{i}(ZBack)) = max(S{j}(Z),S{j}(ZBack)),](https://render.githubusercontent.com/render/math?math=max%28S%7Bi%7D%28Z%29%2CS%7Bi%7D%28ZBack%29%29%20%3D%20max%28S%7Bj%7D%28Z%29%2CS%7Bj%7D%28ZBack%29%29%2C)

we want to replace those samples with a single new sample that has an
appropriate opacity and color.

For two overlapping volume samples, the opacity and color of the new
sample should be the same as what one would get from splitting the
original samples into a very large number of shorter sub-samples,
interleaving the sub-samples, and compositing them back together with a
series of “over” operations.

For a color channel, *c*, and its associated alpha channel, ![\alpha](https://render.githubusercontent.com/render/math?math=%5Calpha), we
can compute the opacity and color of the new sample as follows:

![S_{i,new}(alpha) = 1 - ( {1 - S}{i}(alpha) ) bullet left( {1 - S}{j}(alpha))](https://render.githubusercontent.com/render/math?math=S_%7Bi%2Cnew%7D%5Cleft%28%20%5Calpha%20%5Cright%29%20%3D%201%20-%20%5Cleft%28%20%7B1%20-%20S%7D%7Bi%7D%28%5Calpha%29%20%5Cright%29%20%5Cbullet%20%5Cleft%28%20%7B1%20-%20S%7D%7Bj%7D%28%5Calpha%29%20%5Cright%29)


![matrix](https://render.githubusercontent.com/render/math?math=S_%7Bi%2Cnew%7D%28%20c%20%29%20%3D%20%5C%7B%5Cbegin%7Bmatrix%7D%5Cfrac%7BS_%7Bi%7D%28%20c%20%29%20%2B%20S_%7Bj%7D%28c%29%7D%7B2%7D%2C%20%26%20S_%7Bi%7D%28%20%5Calpha%20%29%20%3D%201%5C%20%5Ctext%7Band%7D%5C%20S_%7Bj%7D%28%20%5Calpha%20%29%20%3D%201%20%5C%5C%20S_%7Bi%7D%28%20c%20%29%2C%20%26%20S_%7Bi%7D%28%20%5Calpha%20%29%20%3D%201%5C%20%5Ctext%7Band%7D%5C%20S_%7Bj%7D%28%20%5Calpha%20%29%20%3C%201%20%5C%5C%20S%7Bi%7D%28c%29%26%20S_%7Bi%7D%28%20%5Calpha%20%29%20%3C%201%5C%20%5Ctext%7Band%7D%5C%20S_%7Bj%7D%28%20%5Calpha%20%29%20%3D%201%5C%5C%20%5Cfrac%7BS%7Bi%7D%28c%29%20%5Cbullet%20v%7Bi%7D%20%2B%20S%7Bj%7D%28c%29%5Cbullet%20v_%7Bj%7D%29%7D%7Bw%7D%20%26%20S_%7Bi%7D%28%20%5Calpha%20%29%20%3C%201%5C%20%5Ctext%7Band%7D%5C%20S_%7Bj%7D%28%20%5Calpha%20%29%20%3C%201%20%5Cend%7Bmatrix%7D)

where

![u_{k} = { begin{matrix} {- log}( 1 - S_{k}( alpha ) ), & S_{k}( alpha ) > 0 0, & S_{k}( alpha ) = 0 end{matrix} }](https://render.githubusercontent.com/render/math?math=u_%7Bk%7D%20%3D%20%7B%20%5Cbegin%7Bmatrix%7D%20%7B-%20log%7D%28%201%20-%20S_%7Bk%7D%28%20%5Calpha%20%29%20%29%2C%20%26%20S_%7Bk%7D%28%20%5Calpha%20%29%20%3E%200%20%5C%5C%200%2C%20%26%20S_%7Bk%7D%28%20%5Calpha%20%29%20%3D%200%20%5C%5C%20%5Cend%7Bmatrix%7D%20%7D)

![v_{k} = {begin{matrix} frac{u_{k}}{S_{k}\( alpha )}, & S_{k}( alpha ) > 0 1, & S_{k}( alpha ) = 0 \end{matrix}}](https://render.githubusercontent.com/render/math?math=v_%7Bk%7D%20%3D%20%7B%5Cbegin%7Bmatrix%7D%20%5Cfrac%7Bu_%7Bk%7D%7D%7BS_%7Bk%7D%5C%28%20%5Calpha%20%29%7D%2C%20%26%20S_%7Bk%7D%28%20%5Calpha%20%29%20%3E%200%20%5C%5C%201%2C%20%26%20S_%7Bk%7D%28%20%5Calpha%20%29%20%3D%200%20%5Cend%7Bmatrix%7D%7D)

with *k = i* or *k = j*, and

![w = {begin{matrix} frac{S_{i,new}( alpha )}{u_{i} + u_{j}}, & u_{i} + u_{j} neq 0 1, & u_{i} + u_{j} = 0 end{matrix}}](https://render.githubusercontent.com/render/math?math=w%20%3D%20%7B%5Cbegin%7Bmatrix%7D%20%5Cfrac%7BS_%7Bi%2Cnew%7D%28%20%5Calpha%20%29%7D%7Bu_%7Bi%7D%20%2B%20u_%7Bj%7D%7D%2C%20%26%20u_%7Bi%7D%20%2B%20u_%7Bj%7D%20%5Cneq%200%20%5C%5C%201%2C%20%26%20u_%7Bi%7D%20%2B%20u_%7Bj%7D%20%3D%200%20%5C%5C%20%5Cend%7Bmatrix%7D%7D)

Evaluating the expressions above directly can lead to large rounding
errors when the opacity of one or both of the input samples is very
small. For C++ code that computes ![S_{i,new}( alpha )](https://render.githubusercontent.com/render/math?math=S_%7Bi%2Cnew%7D%5C%28%20%5Calpha%20%29) and
![S_{i,new}( c )](https://render.githubusercontent.com/render/math?math=S_%7Bi%2Cnew%7D%28%20c%20%29) in a numerically robust way, see page 15 of
this document.

For details on how the expressions for ![S_{i,new}( alpha )](https://render.githubusercontent.com/render/math?math=S_%7Bi%2Cnew%7D%28%20%5Calpha%20%29)
and ![S_{i,new}( c )](https://render.githubusercontent.com/render/math?math=S_%7Bi%2Cnew%7D%28%20c%20%29), can be derived, see Peter Hillman’s
paper, “The Theory of OpenEXR Deep Samples”

Note that the expressions for computing ![S_{i,new}( alpha )](https://render.githubusercontent.com/render/math?math=S_%7Bi%2Cnew%7D%5C%28%20%5Calpha%20%29)
and ![S_{i,new}( c )](https://render.githubusercontent.com/render/math?math=S_%7Bi%2Cnew%7D%28%20c%20%29) do not refer to depth at all. This
allows us to reuse the same expressions for merging two perfectly
overlapping (that is, coincident) point samples.

A point sample cannot perfectly overlap a volume sample; therefore point
samples are never merged with volume samples.

<span id="_Toc370462571" class="anchor"></span>

Making an Image Tidy
--------------------

An image is made tidy by making each of its pixels tidy. A pixel is made
tidy in three steps:

1.  Split partially overlapping samples: if there are indices *i* and
    *j* such sample *i* is either a point or a volume sample, sample *j*
    is a volume sample, and
    ![S_{j}( Z ) < S_{i}( Z ) < S_{j}(ZBack)](https://render.githubusercontent.com/render/math?math=S_%7Bj%7D%28%20Z%20%29%20%3C%20S_%7Bi%7D%28%20Z%20%29%20%3C%20S_%7Bj%7D%28ZBack%29), then
    split sample *j* at *![S_{i}( Z )](https://render.githubusercontent.com/render/math?math=S_%7Bi%7D(%20Z%20))* as shown on page 10 of
    this document. Otherwise, if there are indices *i* and *j* such that
    samples *i* and *j* are volume samples, and
    ![S_{j}( Z ) < S_{i}( Z ) < S_{j}(ZBack)](https://render.githubusercontent.com/render/math?math=S_%7Bj%7D%28%20Z%20%29%20%3C%20S_%7Bi%7D%28%20Z%20%29%20%3C%20S_%7Bj%7D%28ZBack%29),
    then split sample *j* at *![S_{i}( ZBack)](https://render.githubusercontent.com/render/math?math=S_%7Bi%7D(%20ZBack))*. Repeat
    this until there are no more partially overlapping samples.

[[https://github.com/smartin-13/openexr/blob/master/docs/documentation/images/Interpreting_OpenEXR_Deep_Pixels_graph5.png]]


2.  Merge overlapping samples: if there are indices *i* and *j* such
    that samples *i* and *j* overlap perfectly, then merge those two
    samples as shown in “Merging Overlapping Samples,” above. Repeat
    this until there are no more perfectly overlapping samples.

[[https://github.com/smartin-13/openexr/blob/master/docs/documentation/images/Interpreting_OpenEXR_Deep_Pixels_graph6.png]]

3.  Sort the samples according to *Z* and *ZBack* (see “Sorted,
    Non-Overlapping and Tidy Images” on page 5).

[[https://github.com/smartin-13/openexr/blob/master/docs/documentation/images/Interpreting_OpenEXR_Deep_Pixels_graph7.png]]

Note that this procedure can be made more efficient by first sorting the
samples, and then splitting and merging overlapping samples in a single
front-to-back sweep through the sample list.

Merging two Images
------------------

Merging two deep images forms a new deep image that represents all of
the objects contained in both of the original images. Conceptually, the
deep image “merge” operation is similar to the “over” operation for flat
images, except that the “merge” operation does not distinguish between a
foreground and a background image.

Since deep images are not required to be tidy, the “merge” operation is
trivial: for each output pixel, concatenate the sample lists of the
corresponding input pixels.

Flattening an Image
-------------------

Flattening produces a flat image from a deep image by performing a
front-to-back composite of the deep image samples. The “flatten”
operation has two steps:

1.  Make the deep image tidy.

2.  For each pixel, composite sample *0* over sample *1*. Composite the
    result over sample *2*, and so on, until sample *n - 1* is reached.

Note that this is equivalent to computing
![A( max( S_{n - 1}( Z ),S_{n - 1}( ZBack ) ) )](https://render.githubusercontent.com/render/math?math=A%28%20max%28%20S_%7Bn%20-%201%7D%28%20Z%20%29%2CS_%7Bn%20-%201%7D%28%20ZBack%20%29%20%29%20%29)
for each alpha channel and
![C( max( S_{n - 1}( Z ),S_{n - 1}( ZBack ) ) )](https://render.githubusercontent.com/render/math?math=C%28%20max%28%20S_%7Bn%20-%201%7D%28%20Z%20%29%2CS_%7Bn%20-%201%7D%28%20ZBack%20%29%20%29%20%29)

for each color or auxiliary channel.

There is no single “correct” way to flatten the depth channels. The most
useful way to handle *Z* and *ZBack* depends on how the flat
image will be used. Possibilities include, among others:<span
id="_Toc367720045" class="anchor"></span>

-   Flatten the *Z* channel as if it was a color channel, using *A* as
    the associated alpha channel. For volume samples, replace *Z* with
    the average of *Z* and *ZBack* before flattening. Either
    discard the *ZBack* channel, or use the back of the last
    sample,
    ![max( S_{n - 1}( Z ),S_{n - 1}( ZBack ))](https://render.githubusercontent.com/render/math?math=max%28%20S_%7Bn%20-%201%7D%28%20Z%20%29%2CS_%7Bn%20-%201%7D%28%20ZBack%20%29%20%29),
    as the *ZBack* value for the flat image.

-   Treating *A* as the alpha channel associated with *Z*, find the
    depth where *A(z)* becomes 1.0 and store that depth in the *Z*
    channel of the flat image. If *A(z)* never reaches 1.0, then store
    either infinity or the maximum possible finite value in the flat
    image.

-   Treating *A* as the alpha channel associated with *Z*, copy the
    front of the first sample with non-zero alpha and the front of the
    first opaque sample into the *Z* and *ZBack* channels of the
    flat image.

Opaque Volume Samples
=====================

Volume samples represent regions along the *z* axis of a pixel that are
filled with a medium that absorbs light and also emits light towards the
camera. The intensity of light traveling through the medium falls off
exponentially with the distance traveled. For example, if a one unit
thick layer of fog absorbs half of the light and transmits the rest,
then a two unit thick layer of the same fog absorbs three quarters of
the light and transmits only one quarter. Volume samples representing
these two layers would have alpha 0.5 and 0.75 respectively. As the
thickness of a layer increases, the layer quickly becomes nearly opaque.
A fog layer that is twenty units thick transmits less than one millionth
of the light entering it, and its alpha is 0.99999905. If alpha is
represented using 16-bit floating-point numbers, then the exact value
will be rounded to 1.0, making the corresponding volume sample
completely opaque. With 32-bit floating-point numbers, the alpha value
for a 20 unit thick layer can still be distinguished from 1.0, but for a
25 unit layer, alpha rounds to 1.0. At 55 units, alpha rounds to 1.0
even with 64-bit floating-point numbers.

Once a sample effectively becomes opaque, the true density of the
light-absorbing medium is lost. A one-unit layer of a light fog might
absorb half of the light while a one-unit layer of a dense fog might
absorb three quarters of the light, but the representation of a 60-unit
layer as a volume sample is exactly the same for the light fog, the
dense fog and a gray brick. For a sample that extends from *Z* to
*ZBack*, the function ![alpha(z)](https://render.githubusercontent.com/render/math?math=%5Calpha%28z%29) evaluates to 1.0 for any
*z > Z*. Any object within this layer would be completely hidden, no
matter how close it was to the front of the layer.

[[https://github.com/smartin-13/openexr/blob/master/docs/documentation/images/Interpreting_OpenEXR_Deep_Pixels_graph8.png]]

Application software that writes deep images should avoid generating
very deep volume samples. If the program is about to generate a sample
with alpha close to 1.0, then it should split the sample into multiple
sub-samples with a lower opacity before storing the data in a deep image
file. This assumes, of course, that the software has an internal volume
sample representation that can distinguish very nearly opaque samples
from completely opaque ones, so that splitting will produce sub-samples
with alpha significantly below 1.0.

Appendix: C++ Code
==================

Splitting a Volume Sample
-------------------------
<pre><code>
#include &lt;algorithm&gt;
#include &lt;limits&gt;
#include &lt;cmath&gt;
#include &lt;cassert&gt;

using namespace std;

void
splitVolumeSample

    (float a, float c, // Opacity and color of original sample
     float zf, float zb, // Front and back of original sample
     float z, // Position of split
     float& af, float& cf, // Opacity and color of part closer than z
     float& ab, float& cb) // Opacity and color of part further away than z
{

	//
	// Given a volume sample whose front and back are at depths zf and zb
	// respectively, split the sample at depth z. Return the opacities
	// and colors of the two parts that result from the split.
	//
	// The code below is written to avoid excessive rounding errors when
	// the opacity of the original sample is very small:
	//
	// The straightforward computation of the opacity of either part
	// requires evaluating an expression of the form
	//
	//        1 - pow (1-a, x).
	//
	// However, if a is very small, then 1-a evaluates to 1.0 exactly,
	// and the entire expression evaluates to 0.0.
	//
	// We can avoid this by rewriting the expression as
	//
	//        1 - exp (x * log (1-a)),
	//
	// and replacing the call to log() with a call to the function log1p(),
	// which computes the logarithm of 1+x without attempting to evaluate
	// the expression 1+x when x is very small.
	//
	// Now we have
	//
	//        1 - exp (x * log1p (-a)).
	//
	// However, if a is very small then the call to exp() returns 1.0, and
	// the overall expression still evaluates to 0.0. We can avoid that
	// by replacing the call to exp() with a call to expm1():
	//
	//       -expm1 (x * log1p (-a))
	//
	// expm1(x) computes exp(x) - 1 in such a way that the result is
	accurate
	// even if x is very small.
	//

	assert (zb &gt; zf && z &gt;= zf && z &lt;= zb);

	a = max (0.0f, min (a, 1.0f));

	if (a == 1)
	{
		af = ab = 1;
		cf = cb = c;
	}
	else
	{
		float xf = (z - zf) / (zb - zf);
		float xb = (zb - z) / (zb - zf);

		if (a > numeric_limits\<float\>::min())
		{
			af = -expm1 (xf * log1p (-a));
			cf = (af / a) * c;
			ab = -expm1 (xb * log1p (-a));
			cb = (ab / a) * c;
		}
		else
		{
			af = a * xf;
			cf = c * xf;
			ab = a * xb;
			cb = c * xb;
		}
	}
}

</code></pre>


Merging two Overlapping Samples
-------------------------------

<pre><code>
#include &lt;algorithm&gt;
#include &lt;limits&gt;
#include &lt;cmath&gt;
#include &lt;cassert&gt;

using namespace std;

void
mergeOverlappingSamples

	(float a1, float c1, // Opacity and color of first sample
	float a2, float c2, // Opacity and color of second sample
	float& am, float& cm) // Opacity and color of merged sample

{
	//
	// This function merges two perfectly overlapping volume or point
	// samples. Given the color and opacity of two samples, it returns
	// the color and opacity of the merged sample.
	//
	// The code below is written to avoid very large rounding errors when
	// the opacity of one or both samples is very small:
	//
	// * The merged opacity must not be computed as 1 - (1-a1) * (1-a2).
	// If a1 and a2 are less than about half a floating-point epsilon,
	// the expressions (1-a1) and (1-a2) evaluate to 1.0 exactly, and the
	// merged opacity becomes 0.0. The error is amplified later in the
	// calculation of the merged color.
	//
	// Changing the calculation of the merged opacity to a1 + a2 - a1*a2
	// avoids the excessive rounding error.
	//
	// * For small x, the logarithm of 1+x is approximately equal to x,
	// but log(1+x) returns 0 because 1+x evaluates to 1.0 exactly.
	// This can lead to large errors in the calculation of the merged
	// color if a1 or a2 is very small.
	//
	// The math library function log1p(x) returns the logarithm of
	// 1+x, but without attempting to evaluate the expression 1+x
	// when x is very small.
	//

	a1 = max (0.0f, min (a1, 1.0f));
	a2 = max (0.0f, min (a2, 1.0f));

	am = a1 + a2 - a1 * a2;

	if (a1 == 1 && a2 == 1)
	{
		cm = (c1 + c2) / 2;
	}
	else if (a1 == 1)
	{
		cm = c1;
	}
	else if (a2 == 1)
	{
		cm = c2;
	}
	else
	{
		static const float MAX = numeric_limits&lt;float&gt;::max();

		float u1 = -log1p (-a1);
		float v1 = (u1 < a1 * MAX)? u1 / a1: 1;

		float u2 = -log1p (-a2);
		float v2 = (u2 < a2 * MAX)? u2 / a2: 1;

		float u = u1 + u2;
		float w = (u > 1 || am < u * MAX)? am / u: 1;

		cm = (c1 * v1 + c2 * v2) * w;

	}

}
</code></pre>