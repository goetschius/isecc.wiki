### Intro

This is a very common pipeline if you suspect partial occupancy of a binding partner (Fab, receptor), due to either:

* Insufficient incubation conditions (not enough Fab/receptor)
* Symmetry clash

Basically, you want to take your subparticles through 3D classification in relion, without altering the icosahedrally-derived subparticle origins and poses

### Settings (one example)

Here's one example for you (see screenshots).

Crucial points:

* `fullexpand_initialmodel_c1.mrc` should be from your `--testmode` true run
    * The initialmodel from `--testmode` false is biased by limited views; don't use it!
* You may need to play around with for `Mask diameter value` on the `Optimisation` tab. Let it run for a few iterations, then see how your classes look. If the mask isn't tight enough, restart with a smaller diameter
* Your input star file is `fullexpand_subpart.star`
* **_Do not_** use the `fullexpand_subpart_PRIOR.star` file. That's for local refinement
* You cannot use GPU acceleration if you're not doing alignments (unless this has changed recently)
* Use fast subsets to make the first 10-15 iterations go faster
* See notes below on [[Making a good mask|https://github.com/goetschius/isecc/wiki/Subparticle-Classification-%28without-alignment%29#making-a-good-mask-for-classification]]. _You'll probably want to use a reference mask to isolate your Fab of interest from nearby sites_

![image](https://user-images.githubusercontent.com/108423095/176754642-eaea5487-86a1-4c1b-bcf0-1e49ead3f697.png)

![image](https://user-images.githubusercontent.com/108423095/176754679-7a4b3f2b-c45f-46d3-a44a-ee3a9ca53774.png)


### Making a good mask for classification

* A cylindrical mask can do a good job of isolating your binding site from pesky neighboring binding sites.
```
    module load eman2

    e2proc3d.py Class3D/jobXXX/run_it050_class001.mrc cylinder_40.mrc --process testimage.cylinder:radius=36.36
```
* Where `Class3D/jobXXX/run_it050_class001.mrc` is ANY volume of the correct box size. (No other information is used from that file)
* Radius value (36.36) is in pixels, so divide your desired value in Å (40) by the pixel size (usually 1.1Å for us).
    * _Correct me if I'm wrong_, documentation isn't great on this parameter
```
    module unload eman2/master

    module load relion/3.1
```
* Then make a mask in relion
```
    Input: cylinder_40A.mrc

    Lowpass filter: 15 Å

    Pixel size: 1.1 Å

    Initial binarization threshold: 0.1

    Extend binary: 0

    Extend soft-edge: 3
```
* Now you have a 40Å radius mask, with additional 3.3Å soft edge.
* **Always open the new mask along with your 3D volume to determine if adjustments are needed.**
* Better still, open your 3D classes after 10 or so iterations to ensure you're not wasting your time!

### Examples
---
#### CPV-Fab14

* Fab near threefold symmetry axis, no clash.
* Krios data
* Requested 6 classes. One was occupied at the central location; others were unoccupied.
* Approximately 15% saturated.
* Used spherical mask.

![image](https://user-images.githubusercontent.com/108423095/176758326-443d7b63-232e-4196-9d2d-4b55644c8872.png)

#### CPV-FabE

* Fab near twofold symmetry axis, near clash
* Polara data
* Approximately 50% saturated
* Used soft, cylindrical mask.

![image](https://user-images.githubusercontent.com/108423095/176758366-9be736d7-f163-4934-9e91-2ba1f16d413e.png)

#### Another virus + Fab

* Fab near threefold symmetry axis, strong clash, only 1 allowed
* Classes shown in purple, gold, grey
* Asked for 6 classes. 3 unique rotations were represented. 2 classes were indeterminate (mixed, poor SNR). 2 classes represented the same state.
* Full "saturation" of the the 20 accessible binding sites
* Used spherical mask.

![image](https://user-images.githubusercontent.com/108423095/176758393-f7435807-acfc-4501-a816-14a0a2601f0f.png)

#### Another virus + Fab

* Fab near the fivefold symmetry axis, but without clash
* Asked for 6 classes; 5 were occupied, one unoccupied
* Approximately 55% saturation achieved.
* Used soft, cylindrical mask.

* Geometry

![image](https://user-images.githubusercontent.com/108423095/176758420-d16e85b9-241a-482d-b27f-170d6992ee6a.png)

* Classes

![image](https://user-images.githubusercontent.com/108423095/176758449-ebc24f53-ef97-4ccf-83f9-a3167d532516.png)

 
