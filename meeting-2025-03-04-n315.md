## Context

* Just processing the raw kinematics we've been discussing over email into kinematic we can feed into the code. Here are some diagnositcs for these new kinematics.


## Plots

* As a quick reminder, we want to reminimize a set of kinematics using the Barth stars with bias set to 0.2. I'm using my verison of the kinematics (Emily and I perfectly agree in the fiducial fits) since it's a bit easier to put these in input-file form. 
* I've then point-symmetrized these kinematics as we have done in the past, and here's the resulting diagnostic plots:

||Radial Moments|Input Maps|
|---|--------------|----------|
|       |[[images/250304/radial_moments_250304_base_bias_0p92.png]]|[[images/250304/kinematic_maps_250304_base_bias_0p92.png]]|
|Cropped/Mitchell|[[images/250304/radial_moments_cropped250304_base_bias_0p92.png]]|[[images/250304/kinematic_maps_mitchell_250304_base_bias_0p92.png]]|

* I've pulled the same plots from the paper (with the unfolded moments) for quick comparison:

|Radial Moments|Maps|
|-----|-----|
|[[images/250304/250121_moments_tex_small-1.png]]|[[images/250304/maps_with_contours_tex_masked_axis_changes-1.png]]|

#### Strange Spectra

* As we talked about briefly over email, three of the bins in both mine and Emily's reductions have sigma ~> 700 km/s, but this was not the case in my original reduction. Here are those three spectra:

|Bin|Plot|
|---|----|
|148|[[images/250304/pPXF_plot_00148-1.png]]|
|238|[[images/250304/pPXF_plot_00238-1.png]]|
|247|[[images/250304/pPXF_plot_00247-1.png]]|