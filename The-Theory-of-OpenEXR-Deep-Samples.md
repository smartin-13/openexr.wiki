The Theory of OpenEXR Deep Samples

Peter Hillman  
Weta Digital Ltd

<span id="anchor"></span>Definitions
====================================

*r* ratio of length of original sample to a subsample: 0 &le; *r* &le; 1

C<sub>i</sub>   Colour of sample *i*

C&prime;<sub>i</sub>   Colour of a subsample of  *i*

&alpha;<sub>i</sub>   alpha value of sample *i*

&alpha;&prime;<sub>i</sub>   alpha value of a subsample of *i*

*T*<sub>i</sub>   transparency/transmission of sample *i*; T<sub>a</sub> = 1 - &alpha;<sub>a</sub>

*<b>c<sub>i</sub></b>* colour per unit length (‘instantaneous colour’) of *i*

*t<sub>i</sub>*   transparency per unit length (‘intenstaneous transparency’) of *i*

Subscripts <sub>a</sub> and <sub>b</sub> refer to the input samples; subscript <sub>c</sub> refers to the
combined output sample

<span id="anchor"></span>Sample model
=====================================

Many deep compositing operations require subdividing a sample into two
subsamples, or else clipping a sample at a given point. When this
happens, the alpha value of the subsample(s) must be recomputed, and the
colour will also change. To derive an equation for computing the new
alpha, the amount of light attenuated by each subsample must be
considered.

Light passing through a light absorbing object will by attenuated
according to the *transparency* of the object. Thus, if is the amount of
light entering the object, the light leaving the object is given by

<span name="eqn-absorb">![o = t * i](https://render.githubusercontent.com/render/math?math=o%20%3D%20t%20%5Ccdot%20i)</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(1)


<span name="figure-1">![arrows](https://github.com/smartin-13/openexr/blob/master/docs/documentation/images/twosamples.png)</span>

*Figure 1: Light passing through multiple objects from left to right. Each object
attenuates a fraction of the light*


Where light passes through two objects, as in Figure [1](#figure-1), the
light is attenuated twice (the output from the first is fed into second)

<span name="eqn-two">![o = t2 · (t1 · i) ](https://render.githubusercontent.com/render/math?math=o%20%3D%20t2%20%5Ccdot%20%28t1%20%5Ccdot%20i%29)</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(2)

where *t<sub>2</sub>* and *t<sub>1</sub>* are the transmission of the individual samples. In general, if
the transmission of all objects are the same, the light emerging from
adjacent samples is given by the *Beer-Lambert* law:

<span name="beer">![o = i * t^n](https://render.githubusercontent.com/render/math?math=o%20%3D%20i%20%5Ccdot%20t%5En)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(3)

![T = frac{o}{i} = t^n](https://render.githubusercontent.com/render/math?math=T%20%3D%20%5Cfrac%7Bo%7D%7Bi%7D%20%3D%20t%5En)</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(4)


where *T* is the total transmission. If *t* is considered the *transmission per
unit length* and *n* the length, the equation is continuous, applying also
for non-integer values of *n<sup>1</sup>*.

An OpenEXR deep sample can then be modelled as an object of a specified
length *n* which absorbs light according to equation [(3)](#beer).

<span id="anchor"></span>Alpha vs Transparency
----------------------------------------------

OpenEXR images use alpha instead of transparency. ![T = 1 -  alpha : if alpha  = 1 (so T = 0)](https://render.githubusercontent.com/render/math?math=T%20%3D%201%20-%20%5C%20%5Calpha%20%3A%20if%20%5C%20%5Calpha%20%3D%201)
 : if (so ![T](https://render.githubusercontent.com/render/math?math=T%20) = 0) then all
light is absorbed; if &alpha; = 0 (so ![T](https://render.githubusercontent.com/render/math?math=T%20) = 0 = 1 ), then all light is transmitted and the
material is transparent. Substituting ![T](https://render.githubusercontent.com/render/math?math=T%20) = 0 into
[(1)](#eqn-absorb) and [(2)](#eqn-two) gives the
*screen* compositing operation:

<span name="eqn-screen">![alpha_{c} = 1 -(1 - alpha_{1})(1 - alpha_{2})](https://render.githubusercontent.com/render/math?math=%5Calpha_%7Bc%7D%20%3D%201%20-%281%20-%20%5Calpha_%7B1%7D%29%281%20-%20%5Calpha_%7B2%7D%29)</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(5)


where &alpha;<sub>c</sub> is the combined alpha value, and &alpha;<sub>1</sub> and &alpha;<sub>2</sub> are the alpha values of the
two samples.

Throughout this document, ![T](https://render.githubusercontent.com/render/math?math=T%20) is preferred to &alpha; where it gives simpler
equations.

<span id="anchor"></span>Computing 
----------------------------------

OpenEXR images samples store the of the entire sample. This gives us the
total transmission of the sample, not the transmission per unit length .
Rearranging [(3)(4)](#beer) gives

<span name="eqn-t">![t = T^{tfrac{1}{n}}](https://render.githubusercontent.com/render/math?math=t%20%3D%20T%5E%7B%5Ctfrac%7B1%7D%7Bn%7D%7D)</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(6)


<span id="anchor-1"></span>Sample properties
--------------------------------------------

The following are assumptions made by the formulas derived here:

-   Samples have **constant optical density and colour**: if a sample
    has length *n* and a subsample of length n&prime; is extracted from it, the RGBA
    colour of the subsample will be the same regardless from where in
    the sample it is extracted. In particular, if a sample is split into *k*
    subsamples of equal length, each subsample will have the same RGBA
    colour.
-   Sample attenuation is **non-scattering** and **pixel independent**:
    light travelling through the sample is either absorbed or
    transmitted; it is not reflected back down the sample or scattered
    into neighbouring samples. Scattering causes point lights to appear
    blurred when passing through fog, and also tends to make fog look
    more optically dense than it really is, since detail is lost very
    quickly, even though light is being transmitted. This effect is not
    modelled with OpenEXR volumetric samples, and must be approximated
    by including the scattered light within the volume or applied as a
    post-process. Since the light attenuation profile throughout a pixel
    will not follow the Beer-Lambert equation
    [(3)(4)](#beer), extra samples must be used to model the
    pixel.
-   Sample behaviour is **unit** and **scale independent**: if a sample
    is divided into *k* subsamples of equal length, then scaling the depth
    channels *z*<sub>front</sub> and *z*<sub>back</sub> of
    the deep image will not change the colour of the samples. When
    merging two deep images, prescaling the depth of each image by the
    same amount then merging the images is identical to merging the
    original images then scaling the depth of the result. This scaling
    property allows any unit to be used to store depth, and the unit to
    be changed by scaling the depth channels without modification of the
    RGBA channels.
-   Sample behaviour is **position independent**: moving a sample in
    depth will not change the RGBA values obtained by subdividing it. If
    a sample is *10* units long and a subsample of *2* units extracted from it,
    the subsample will have the same RGBA values regardless of the
    position in depth of the sample. Shifting two images by adding a
    constant *c* to the depth channels of each image then merging them is
    identical to merging the original images then shifting the result.
-   Sample splitting is **non-destructive**: using the equations derived
    here, the samples of a pixel can be arbitrarily subdivided.
    Recombining the subsamples with the *over* compositing operation
    will yield the RGBA colour of the original sample (assuming
    sufficient numerical precision).

<span id="anchor-1"></span>Sample splitting
===========================================

<span id="anchor-1"></span>Alpha of a subsample
-----------------------------------------------

When a subsample of length n&prime; is extracted from an original sample of
length *n*, the alpha value &alpha;&prime; for subsample must be computed.

The total transmission ![T^0 = t^{n'}](https://render.githubusercontent.com/render/math?math=T%5E%7B%27%7D%20%3D%20t%5E%7Bn%27%7D). Substituting for computed for the entire sample length using [(6)](#eqn-t) gives:

![t{'} = (T^tfrac{1}{n})^{n'}](https://render.githubusercontent.com/render/math?math=T%7B%27%7D%20%3D%20%28T%5E%5Cfrac%7B1%7D%7Bn%7D%29%5E%7Bn%27%7D)

![t{'} = (T^tfrac{n'}{n})](https://render.githubusercontent.com/render/math?math=T%7B%27%7D%20%3D%20T%5E%5Cfrac%7Bn%27%7D%7Bn%7D)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(7)


Here, *n* refers to the *length* of the original sample, but samples are
specified in OpenEXR with a front and back depth. Thus, if a sample *T* with
front and back depths*zfront* and *zback* is split at point in space, the transmission
T&prime; of the front subsample is given by

![T{'} =T^frac{z-zfront}{zback-zfront}](https://render.githubusercontent.com/render/math?math=T%7B%27%7D%20%3DT%5E%5Cfrac%7Bz-zfront%7D%7Bzback-zfront%7D)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(8)

![alpha{'} =1 - (1 - alpha)^\frac{z-zfront}{zback-zfront}](https://render.githubusercontent.com/render/math?math=%5Calpha%7B%27%7D%20%3D1%20-%20%281%20-%20%5Calpha%29%5E%5Cfrac%7Bz-zfront%7D%7Bzback-zfront%7D)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(9)


Since ![(z - zfront)/(zback - zfront)](https://render.githubusercontent.com/render/math?math=%28z%20-%20zfront%29/%28zback%20-%20zfront%29)
 is the *ratio of the original sample length
to the extracted sample length*, we can substitute this ratio for *r* for
the remainder. This is equivalent to considering subdivision of a sample
of unit length.

<span id="anchor-1"></span>Colour of a subsample
------------------------------------------------

A sample with RGB information is modelled as a cylinder. The alpha
channel(s) of the sample are represented by some non-scattering,
absorbent material within it, which attenuates the light passing through
the sample. The colour channel(s) of the sample is represented by
infinitely many light sources, which emit coloured light (but don’t
absorb anything), with identical intensities **c** , evenly spaced through the
sample, as shown in Figure [(2)](#figure-2).


A light source at distance into the sample will be attenuated by the
amount of absorber between it and the front of the sample. According to
Beer-Lambert, the total transmission of that part of the sample *t* is given
by

![t' = T^x](https://render.githubusercontent.com/render/math?math=t%27%20%3D%20T%5Ex)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(10)

![alpha' = 1 = (1 - alpha)^x](https://render.githubusercontent.com/render/math?math=%5Calpha%27%20%3D%201%20%3D%20%281%20-%20%5Calpha%29%5Ex)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(11)

The light which reaches the front of the sample from the individual
light source at distance *x* is **c***T*<sup>x</sup>. If there were an finite number *N* sources, the total light reaching the front of the sample would be:

<span name="eqn-12">![arrows](https://github.com/smartin-13/openexr/blob/master/docs/documentation/images/deepPixels_eqn12.gif)</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(12)

<span name="figure-2">![arrows](https://github.com/smartin-13/openexr/blob/master/docs/documentation/images/drawing.png)</span> 

**Figure 2:** Model for a sample with colour and alpha. The grey box is light
absorbent material with transparency *t*; the red dots are light sources
each of which has colour.

where *k/N* is the position of light *k*, equal to *x*. As *N* tends to infinity, this becomes

<span name="eqn-solve">![eqn 13 and 14](https://github.com/smartin-13/openexr/blob/master/docs/documentation/images/deepPixels_eqn13_14.png)</span>

The value **C** is the sample’s RGB value, as stored in the OpenEXR image.
Rearranging ([\[eqn:solve\]](#eqn-solve)) gives us the colour of each
light (or perhaps the ‘instantaneous colour’ of the sample) 

<span name="eqn-little">![\mathbf{c} = \frac{\mathbf{C}\log(T)}{T-1} ](https://render.githubusercontent.com/render/math?math=%5Cmathbf%7Bc%7D%20%3D%20%5Cfrac%7B%5Cmathbf%7BC%7D%5Clog%28T%29%7D%7BT-1%7D)</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(15)

If the entire sample is reduced to a subsample length *r* , only a
subsection of lights are included, and we must compute the new RGB
colour **C**&prime; for the subsample. Hence:

<span name="eqn-reduced">![\mathbf{C'} = \int_0^{r}\mathbf{c}{T}^xdx = \frac{\mathbf{c}(T^{r}-1)}{\log(T)}](https://github.com/smartin-13/openexr/blob/master/docs/documentation/images/deepPixels_eqn-reduced.png)</span>


Substituting for **c** from ([\[eqn:little\]](#eqn-little)) gives

![begin{align*}mathbf{C'}&=frac{mathbf{C}log(T)}{T-1}frac{(T^{r}-1)}{log(T)} &=mathbf{C}frac{(T^{r}-1)}{T-1} end{align*}](https://render.githubusercontent.com/render/math?math=%5Cbegin%7Balign*%7D%20%5Cmathbf%7BC%27%7D%26%3D%5Cfrac%7B%5Cmathbf%7BC%7D%5Clog%28T%29%7D%7BT-1%7D%5Cfrac%7B%28T%5E%7Br%7D-1%29%7D%7B%5Clog%28T%29%7D%20%5C%5C%20%26%3D%5Cmathbf%7BC%7D%5Cfrac%7B%28T%5E%7Br%7D-1%29%7D%7BT-1%7D%20%5Cend%7Balign*%7D)


Noting that ![T - 1 = -alpha](https://render.githubusercontent.com/render/math?math=T%20-%201%20%3D%20-%5Calpha) and ![T^{r} - 1 = T^{'} - 1 = - alpha^{'}](https://render.githubusercontent.com/render/math?math=T%5E%7Br%7D%20-%201%20%3D%20T%5E%7B%27%7D%20-%201%20%3D%20-%20%5Calpha%5E%7B%27%7D)

and multiplying top and bottom by *-1* gives:

<span name="eqn-splitcolour">![\mathbf{C'}=\mathbf{C}\frac{\alpha'}{\alpha}](https://render.githubusercontent.com/render/math?math=%5Cmathbf%7BC%27%7D%3D%5Cmathbf%7BC%7D%5Cfrac%7B%5Calpha%27%7D%7B%5Calpha%7D)</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(16)


This is exactly equivalent to **unpremultiplying** the colour by the
original alpha value, computing the new alpha value, and
**premultiplying** by the new value.

<span id="anchor-1"></span>Splitting transparent samples
--------------------------------------------------------

When &alpha; *= 0* (or alternatively, *T = 1*), equation
([\[eqn:splitcolour\]](#eqn-splitcolour)) requires a division by zero. A
special case is derived for . The sample model of
Figure [2](#figure-2) with the colour provided by many light sources
still applies, but there is no attenuation. Therefore, each light
contributes equally to the observed colour *C*. The ‘instantaneous’ colour
equals the final colour, (assuming sample length is normalised to 1)

<span name="eqn-little">![\mathbf{C} = \int_{0}^{1} \mathbf{c} \ \mathbf{d}x](https://render.githubusercontent.com/render/math?math=%5Cmathbf%7BC%7D%20%3D%20%5Cint_%7B0%7D%5E%7B1%7D%20%5Cmathbf%7Bc%7D%20%5C%20%5Cmathbf%7Bd%7Dx)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(17)

![\mathbf{C} = \mathbf{c} ](https://render.githubusercontent.com/render/math?math=%5Cmathbf%7BC%7D%20%3D%20%5Cmathbf%7Bc%7D)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(18)</span>


A subsection of length is given by

![\begin{align} \mathbf{C'}&=\int_0^r \mathbf{c} \ \mathbf{d}x \nonumber \\ \mathbf{C'}&=r\mathbf{C} \tag{19} \end{align}](https://render.githubusercontent.com/render/math?math=%5Cbegin%7Balign%7D%20%5Cmathbf%7BC%27%7D%26%3D%5Cint_0%5Er%20%5Cmathbf%7Bc%7D%20%5C%20%5Cmathbf%7Bd%7Dx%20%5Cnonumber%20%5C%5C%20%5Cmathbf%7BC%27%7D%26%3Dr%5Cmathbf%7BC%7D%20%5Ctag%7B19%7D%20%5Cend%7Balign%7D)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(19)


That is, if \alpha *- 0*, then scaling a sample’s length by scales the colour by the
same amount.

<span id="anchor-1"></span>Sample merging
=========================================

Now, consider combining two samples *a* and *b* together. This operation is
required when “tidying” a deep sample list, which is essential before
flattening a deep image into a regular one. We assume that *zfront<sub>a</sub> = zfront<sub>b</sub>* and
*zback<sub>a</sub> = zback<sub>b</sub> so the lengths
of each sample are the same, and they fully overlap in space. If this is
not the case, the samples should be subdivided and those subsamples
merged separately as described in the document “Interpreting OpenEXR
Deep Samples”

Again, the sample model from Figure [2](#figure-2) is used. However,
at each location, there are now two light sources, **c<sub>a</sub>** and **c<sub>b</sub>**, and the light
is attenuated by both **t<sub>a</sub>** and **t<sub>b</sub>** . We can treat this as being attenuated first
by **t<sub>b</sub>**, then by **t<sub>a</sub>**, so the total light reaching the end of the sample is:

![\mathbf{c_c}=(\mathbf{c_a}+\mathbf{c_b})(T_{a}T_b)^{x}](https://render.githubusercontent.com/render/math?math=%5Cmathbf%7Bc_c%7D%3D%28%5Cmathbf%7Bc_a%7D%2B%5Cmathbf%7Bc_b%7D%29%28T_%7Ba%7DT_b%29%5E%7Bx%7D)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(20)

By substitution into ([\[eqn:solve\]](#eqn-solve)) and then substituting
for **c<sub>a</sub>** and **c<sub>b</sub>** from ([\[eqn:little\]](#eqn-little)) gives

![\begin{align*}\mathbf{C_c}&=\frac{(\mathbf{c_a}+\mathbf{c_b})(T_aT_b-1)}{\log(T_aT_b)}\\ \mathbf{C_c}&=\frac{\left(\frac{\mathbf{C_a}\log(T_a)}{T_a-1} + \frac{\mathbf{C_b}\log(T_b)}{T_b-1}\right)\left(T_aT_b-1\right)}{\log(T_aT_b)}\\ \mathbf{C_c}&=\frac{\left(\frac{\mathbf{C_a}\log(1-\alpha_a)}{-\alpha_a} + \frac{\mathbf{C_b}\log(1-\alpha_b)}{-\alpha_b}\right)\left((1-\alpha_a)(1-\alpha_b)-1\right)}{\log\left((1-\alpha_a)(1-\alpha_b)\right)}\\ \end{align*}](https://render.githubusercontent.com/render/math?math=%5Cbegin%7Balign*%7D%20%5Cmathbf%7BC_c%7D%26%3D%5Cfrac%7B%28%5Cmathbf%7Bc_a%7D%2B%5Cmathbf%7Bc_b%7D%29%28T_aT_b-01%29%7D%7B%5Clog%28T_aT_b%29%7D%5C%5C%20%5Cmathbf%7BC_c%7D%26%3D%5Cfrac%7B%5Cleft%28%5Cfrac%7B%5Cmathbf%7BC_a%7D%5Clog%28T_a%29%7D%7BT_a-1%7D%20%2B%20%5Cfrac%7B%5Cmathbf%7BC_b%7D%5Clog%28T_b%29%7D%7BT_b-1%7D%5Cright%29%5Cleft%28T_aT_b-1%5Cright%29%7D%7B%5Clog%28T_aT_b%29%7D%5C%5C%20%5Cmathbf%7BC_c%7D%26%3D%5Cfrac%7B%5Cleft%28%5Cfrac%7B%5Cmathbf%7BC_a%7D%5Clog%281-%5Calpha_a%29%7D%7B-%5Calpha_a%7D%20%2B%20%5Cfrac%7B%5Cmathbf%7BC_b%7D%5Clog%281-%5Calpha_b%29%7D%7B-%5Calpha_b%7D%5Cright%29%5Cleft%28%281-%5Calpha_a%29%281-%5Calpha_b%29-1%5Cright%29%7D%7B%20%5Clog%5Cleft%28%281-%5Calpha_a%29%281-%5Calpha_b%29%5Cright%29%7D%5C%5C%20%5Cend%7Balign*%7D)

Multiplying both parts of the top line by -1 gives

<span name="eqn-long">![\mathbf{C_c}=\frac{\left(\frac{\mathbf{C_a}\log(1-\alpha_a)}{\alpha_a}+\frac{\mathbf{C_b}\log(1-\alpha_b)}{\alpha_b}\right)\left(1-(1-\alpha_a)(1-\alpha_b)\right)}{\log\left((1-\alpha_a)(1-\alpha_b)\right)}](https://render.githubusercontent.com/render/math?math=%5Cmathbf%7BC_c%7D%3D%5Cfrac%7B%5Cleft%28%5Cfrac%7B%5Cmathbf%7BC_a%7D%5Clog%281-%5Calpha_a%29%7D%7B%5Calpha_a%7D%2B%5Cfrac%7B%5Cmathbf%7BC_b%7D%5Clog%281-%5Calpha_b%29%7D%7B%5Calpha_b%7D%5Cright%29%5Cleft%281-%281-%5Calpha_a%29%281-%5Calpha_b%29%5Cright%29%7D%7B%5Clog%5Cleft%28%281-%5Calpha_a%29%281-%5Calpha_b%29%5Cright%29%7D)</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(21)

Note that the combined transmission is given by ![T_c=T_{a}T_{b}](https://render.githubusercontent.com/render/math?math=T_c%3DT_%7Ba%7DT_%7Bb%7D), implying that the
combined alpha follows the screen equation
([\[eqn:screen\]](#eqn-screen)). Substituting into both top and bottom
of ([\[eqn:long\]](#eqn-long)) gives the formula for final colour:

<span name="eqn-combine">![\mathbf{C_c}=\frac{\left(\frac{\mathbf{C_a}\log(1-\alpha_a)}{\alpha_a} +\frac{\mathbf{C_b}\log(1-\alpha_b)}{\alpha_b}\right)\alpha_c}{\log(1-\alpha_c)}](https://render.githubusercontent.com/render/math?math=%5Cmathbf%7BC_c%7D%3D%5Cfrac%7B%5Cleft%28%5Cfrac%7B%5Cmathbf%7BC_a%7D%5Clog%281-%5Calpha_a%29%7D%7B%5Calpha_a%7D%20%2B%20%5Cfrac%7B%5Cmathbf%7BC_b%7D%5Clog%281-%5Calpha_b%29%7D%7B%5Calpha_b%7D%5Cright%29%5Calpha_c%7D%7B%5Clog%281-%5Calpha_c%29%7D)</span>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(22)



This is the **premultiplied** combined colour. For the unpremultiplied
colour, the *&alpha;<sub>c</sub>* term can be omitted. This gives the transmission weighted
average of the unpremultiplied input colours.

<span id="anchor-1"></span>Merging when one sample is transparent
-----------------------------------------------------------------

Now suppose one of the samples (say, *b*) has no alpha, so *&alpha;<sub>b</sub> = 0* and *T<sub>b</sub> = 1*. From
([\[eqn:transparent\]](#eqn-transparent)), **c<sub>b</sub>** *=* **C<sub>b</sub>**. The combined colour **C<sub>c</sub>** is
attenuated according to *T<sub>a</sub>*, the transmission of *a* alone, and the combined
colour is given by:

![\mathbf{c_c} = (\mathbf{c_a}+\mathbf{C_b})(T_a)^{x}](https://render.githubusercontent.com/render/math?math=%5Cmathbf%7Bc_c%7D%20%3D%20%28%5Cmathbf%7Bc_a%7D%2B%5Cmathbf%7BC_b%7D%29%28T_a%29%5E%7Bx%7D)

and substituting into ([\[eqn:solve\]](#eqn-solve)) gives:

![\begin{align}\mathbf{C_c}&= \frac{(\mathbf{c_a}+\mathbf{C_b})(T_a-1)}{\log(T_a)}\nonumber\\ &=\frac{\left(\frac{\mathbf{C_a}\log(1-\alpha_a)}{-\alpha_a} + \mathbf{C_b}\right)\left((1-\alpha_a)-1\right)}{\log(1-\alpha_a)} \nonumber\\ \mathbf{C_c}&=\frac{\left(\frac{\mathbf{C_a}\log(1-\alpha_a)}{\alpha_a} - \mathbf{C_b}\right)\alpha_a}{\log(1-\alpha_a)} \tag{23}\end{align}](https://render.githubusercontent.com/render/math?math=%5Cbegin%7Balign%7D%5Cmathbf%7BC_c%7D%26%3D%20%5Cfrac%7B%28%5Cmathbf%7Bc_a%7D%2B%5Cmathbf%7BC_b%7D%29%28T_a-1%29%7D%7B%5Clog%28T_a%29%7D%5Cnonumber%5C%5C%20%26%3D%5Cfrac%7B%5Cleft%28%5Cfrac%7B%5Cmathbf%7BC_a%7D%5Clog%281-%5Calpha_a%29%7D%7B-%5Calpha_a%7D%20%2B%20%5Cmathbf%7BC_b%7D%5Cright%29%5Cleft%28%281-%5Calpha_a%29-1%5Cright%29%7D%7B%5Clog%281-%5Calpha_a%29%7D%20%5Cnonumber%5C%5C%20%5Cmathbf%7BC_c%7D%26%3D%5Cfrac%7B%5Cleft%28%5Cfrac%7B%5Cmathbf%7BC_a%7D%5Clog%281-%5Calpha_a%29%7D%7B%5Calpha_a%7D%20-%20%5Cmathbf%7BC_b%7D%5Cright%29%5Calpha_a%7D%7B%5Clog%281-%5Calpha_a%29%7D%20%5Ctag%7B23%7D%5Cend%7Balign%7D)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(23)


<span id="anchor-1"></span>Merging two transparent samples
----------------------------------------------------------

Where both samples are transparent, the colours simply add together:

![\mathbf{C_c}=\mathbf{C_a}+\mathbf{C_b}](https://render.githubusercontent.com/render/math?math=%5Cmathbf%7BC_c%7D%3D%5Cmathbf%7BC_a%7D%2B%5Cmathbf%7BC_b%7D)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(24)

<span id="anchor-1"></span>Merging solid samples
------------------------------------------------

For numerical stability, we must give a sensible value for **C<sub>c</sub>** when *&alpha;<sub>b</sub> = 1*.
Equation ([\[eqn:combine\]](#eqn-combine)) is undefined, since ![\log(1-\alpha_b)=\log(0)=-\infty](https://render.githubusercontent.com/render/math?math=%5Clog%281-%5Calpha_b%29%3D%5Clog%280%29%3D-%5Cinfty). We
follow the initial model of light sources in an absorbing material, but
now the absorbing material absorbs all light. Thus, we must be observing
only its closest light source (that at *x = 0*) in the solid sample: the sample
will absorb light from its other sources. Thus, we can treat *b* as an
infinitely thin ‘discrete’ sample at the front of the sample, which will
block all light behind it; we can simply composite *b* over *a*. Therefore, if *&alpha;<sub>b</sub> = 1*
and *&alpha;<sub>a</sub> < 1*, the total observed colour **C<sub>b</sub>** will be . Transposing *a* and *b* gives **C<sub>c</sub>** *=* **C<sub>a</sub>** if *&alpha;<sub>a</sub> = 1*

Following the definitions above, when *&alpha;<sub>a</sub> = 1* and *&alpha;<sub>b</sub> = 1*, then **C<sub>c</sub>** *=* **C<sub>a</sub>** *+* **C<sub>b</sub>**. However, for
stability, it makes sense to define

![\mathbf{C_c}=\frac{\mathbf{C_a}+\mathbf{C_b}}{2}](https://render.githubusercontent.com/render/math?math=%5Cmathbf%7BC_c%7D%3D%5Cfrac%7B%5Cmathbf%7BC_a%7D%2B%5Cmathbf%7BC_b%7D%7D%7B2%7D)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(25)


This approach gives more stable results when there is random sampling
error in the depth channel. Assume that the front depth of sample
*A* differs by some small amount from that of *B*, so that *z<sub>a</sub> = &delta; + z<sub>b</sub>*. Only the front
sample will be visible: if *&delta; < 0*, then **C<sub>c</sub>** *=* **C<sub>a</sub>**; if *&delta; > 0*, **C<sub>c</sub>** *=* **C<sub>b</sub>**;then . Setting **C<sub>c</sub>** *=* **C<sub>a</sub>** *+* **C<sub>b</sub>** when *&delta; = 0* gives an image which is (potentially) twice as bright. If is random noise due to
sampling, we will get a random pattern of bright pixels whenever *&delta; = 0*. Using
the mean colour seems a safer option. However, this is *not*
associative: when combining three solid samples *d*, *e*, *f* and does not give the
same result as combining first *d* and *e*, then combining the result with *f*.

<span id="anchor-1"></span>Summary
==================================

To **clip a sample** covering range *z<sub>front</sub> --- z<sub>back</sub>* into a subsample *z<sub>front</sub> --- z*, or **extract a subsample** of length *l&prime;* from a sample of length *l*:

![r =\frac{z-z_\textnormal{front}}{z_\textnormal{back}-z_\textnormal{front}} = \frac{l'}{l}](https://render.githubusercontent.com/render/math?math=r%20%3D%5Cfrac%7Bz-z_%5Ctextnormal%7Bfront%7D%7D%7Bz_%5Ctextnormal%7Bback%7D-z_%5Ctextnormal%7Bfront%7D%7D%20%3D%20%5Cfrac%7Bl%27%7D%7Bl%7D)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(26)

![\alpha^{'} = 1-(1-\alpha)^{r}](https://render.githubusercontent.com/render/math?math=%5Calpha%5E%7B%27%7D%20%3D%201-%281-%5Calpha%29%5E%7Br%7D)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(27)

![\mathbf{C'} = \begin{cases} \mathbf{C},& \text{ if } \alpha=0\\ \mathbf{C}\frac{\alpha'}{\alpha},& \text{ otherwise} \end{cases}](https://render.githubusercontent.com/render/math?math=%5Cmathbf%7BC%27%7D%20%3D%20%5Cbegin%7Bcases%7D%20r%5Cmathbf%7BC%7D%2C%26%20%5Ctext%7B%20if%20%7D%20%5Calpha%3D0%5C%5C%20%5Cmathbf%7BC%7D%5Cfrac%7B%5Calpha%27%7D%7B%5Calpha%7D%2C%26%20%5Ctext%7B%20otherwise%7D%20%5Cend%7Bcases%7D)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(28)

where *&alpha;* and *&alpha;&prime;* are the alpha values of the original sample and the subsample
respectively, and **C** and **C&prime;** are the colours of the original sample and the
subsample respectively

To **merge two samples** *a* and *b* into a combined sample *c*:

![\alpha_c = 1-(1-\alpha_a)(1-\alpha_b)](https://render.githubusercontent.com/render/math?math=%5Calpha_c%20%3D%201-%281-%5Calpha_a%29%281-%5Calpha_b%29)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(29)

![\mathbf{C_c} = \begin{cases} \mathbf{C_a} + \mathbf{C_b}, & \text{if } \alpha_a=0 \text { and } \alpha_b=0\\ \mathbf{C_a},& \text{if } \alpha_a=1 \text{ and } \alpha_b <1 \\ \mathbf{C_b},& \text{if } \alpha_b=1 \text{ and } \alpha_a <1 \\ (\mathbf{C_a} + \mathbf{C_b})/2, & \text{if } \alpha_a=1 \text { and } \alpha=1\\ \alpha_a\left(\frac{\mathbf{C_a}\log(1-\alpha_a)}{\alpha_a} - \mathbf{C_b}\right)/\log(1-\alpha_a),& \text {if } 0<\alpha_a<1 \text { and } \alpha_b=0 \\ \alpha_b\left(\frac{\mathbf{C_b}\log(1-\alpha_b)}{\alpha_b} - \mathbf{C_a}\right)/\log(1-\alpha_b),& \text {if } 0<\alpha_b<1 \text { and } \alpha_a=0 \\ \alpha_c\left(\frac{\mathbf{C_a}\log(1-\alpha_a)}{\alpha_a} + \frac{\mathbf{C_b}\log(1-\alpha_b)}{\alpha_b}\right)/\log(1-\alpha_c),& \text{otherwise} \end{cases}](https://render.githubusercontent.com/render/math?math=%5Cmathbf%7BC_c%7D%20%3D%20%5Cbegin%7Bcases%7D%20%5Cmathbf%7BC_a%7D%20%2B%20%5Cmathbf%7BC_b%7D%2C%20%26%20%5Ctext%7Bif%20%7D%20%5Calpha_a%3D0%20%5Ctext%20%7B%20and%20%7D%20%5Calpha_b%3D0%5C%5C%20%5Cmathbf%7BC_a%7D%2C%26%20%5Ctext%7Bif%20%7D%20%5Calpha_a%3D1%20%5Ctext%7B%20and%20%7D%20%5Calpha_b%20%3C1%20%5C%5C%20%5Cmathbf%7BC_b%7D%2C%26%20%5Ctext%7Bif%20%7D%20%5Calpha_b%3D1%20%5Ctext%7B%20and%20%7D%20%5Calpha_a%20%3C1%20%5C%5C%20%28%5Cmathbf%7BC_a%7D%20%2B%20%5Cmathbf%7BC_b%7D%29/2%2C%20%26%20%5Ctext%7Bif%20%7D%20%5Calpha_a%3D1%20%5Ctext%20%7B%20and%20%7D%20%5Calpha%3D1%5C%5C%20%5Calpha_a%5Cleft%28%5Cfrac%7B%5Cmathbf%7BC_a%7D%5Clog%281-%5Calpha_a%29%7D%7B%5Calpha_a%7D%20-%20%5Cmathbf%7BC_b%7D%5Cright%29/%5Clog%281-%5Calpha_a%29%2C%26%20%5Ctext%20%7Bif%20%7D%200%3C%5Calpha_a%3C1%20%5Ctext%20%7B%20and%20%7D%20%5Calpha_b%3D0%20%5C%5C%20%5Calpha_b%5Cleft%28%5Cfrac%7B%5Cmathbf%7BC_b%7D%5Clog%281-%5Calpha_b%29%7D%7B%5Calpha_b%7D%20-%20%5Cmathbf%7BC_a%7D%5Cright%29/%5Clog%281-%5Calpha_b%29%2C%26%20%5Ctext%20%7Bif%20%7D%200%3C%5Calpha_b%3C1%20%5Ctext%20%7B%20and%20%7D%20%5Calpha_a%3D0%20%5C%5C%20%5Calpha_c%5Cleft%28%5Cfrac%7B%5Cmathbf%7BC_a%7D%5Clog%281-%5Calpha_a%29%7D%7B%5Calpha_a%7D%20%2B%20%5Cfrac%7B%5Cmathbf%7BC_b%7D%5Clog%281-%5Calpha_b%29%7D%7B%5Calpha_b%7D%5Cright%29/%5Clog%281-%5Calpha_c%29%2C%26%20%5Ctext%7Botherwise%7D%20%5Cend%7Bcases%7D)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(30)




[^1]: Various forms of the Beer-Lambert law exist, using different
    constants. For example, , where and are the molar absorptivity and
    concentration respectively. This is equivalent to
    ([\[eqn:beer\]](#eqn:beer)) if and
