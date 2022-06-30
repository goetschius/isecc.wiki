### Purpose

* You want to know what information is held in a cryoSPARC metadata file (.cs)
* One of these programs will also tell you the sign of the data
     * This is crucial to know if you're moving from cryoSPARC to RELION

### Example
```
/opt/python/isecc/bin/python3.5 /opt/isecc/current/dump_cs_parameters.py cryosparc_P4_J50_006_particles.cs
```
    Dumping parameters from input:

    Fields are: {'ctf/cs_mm': (dtype('float32'), 161), 'alignments3D/shift_ess': (dtype('float32'), 321), 'blob/shape': (dtype(('<u4', (2,))), 130), 'alignments3D/class_ess': (dtype('float32'), 333), 'blob/path': (dtype('S118'), 8), 'blob/sign': (dtype('float32'), 142), 'alignments3D/image_pow': (dtype('float32'), 297), 'alignments3D/psize_A': (dtype('float32'), 277), 'ctf/df2_A': (dtype('float32'), 173), 'ctf/type': (dtype('S7'), 146), 'alignments3D/error_min': (dtype('float32'), 285), 'ctf/phase_shift_rad': (dtype('float32'), 181), 'uid': (dtype('uint64'), 0), 'ctf/tilt_A': (dtype(('<f4', (2,))), 201), 'ctf/exp_group_id': (dtype('uint32'), 153), 'ctf/trefoil_A': (dtype(('<f4', (2,))), 209), 'ctf/accel_kv': (dtype('float32'), 157), 'alignments3D/split': (dtype('uint32'), 253), 'blob/psize_A': (dtype('float32'), 138), 'ctf/tetra_A': (dtype(('<f4', (4,))), 217), 'alignments3D/pose_ess': (dtype('float32'), 317), 'alignments3D/class_posterior': (dtype('float32'), 325), 'ctf/scale_const': (dtype('float32'), 189), 'alignments3D/cross_cor': (dtype('float32'), 301), 'ctf/df_angle_rad': (dtype('float32'), 177), 'alignments3D/class': (dtype('uint32'), 329), 'alignments3D/error': (dtype('float32'), 281), 'ctf/shift_A': (dtype(('<f4', (2,))), 193), 'ctf/amp_contrast': (dtype('float32'), 165), 'alignments3D/slice_pow': (dtype('float32'), 293), 'alignments3D/shift': (dtype(('<f4', (2,))), 257), 'alignments3D/alpha_min': (dtype('float32'), 309), 'ctf/scale': (dtype('float32'), 185), 'ctf/anisomag': (dtype(('<f4', (4,))), 233), 'alignments3D/alpha': (dtype('float32'), 305), 'blob/idx': (dtype('uint32'), 126), 'alignments3D/weight': (dtype('float32'), 313), 'alignments3D/resid_pow': (dtype('float32'), 289), 'alignments3D/pose': (dtype(('<f4', (3,))), 265), 'ctf/bfactor': (dtype('float32'), 249), 'ctf/df1_A': (dtype('float32'), 169)} 


    Data sign is: -1 : "light-on-dark" relion standard!

    ### Parameters for particle 0 are below: ###

    ctf/cs_mm : 0.01

    alignments3D/shift_ess : 0.0

    blob/shape : [560 560]

    alignments3D/class_ess : 1.0

    blob/path : b'J49/extract/FoilHole_31683199_Data_31682268_31682270_20200731_1308_Fractions_patch_aligned_doseweighted_particles.mrc'

    blob/sign : -1.0

    alignments3D/image_pow : 47489.25

    alignments3D/psize_A : 1.1

    ctf/df2_A : 26803.732

    ctf/type : b'spline'

    alignments3D/error_min : 47284.977

    ctf/phase_shift_rad : 0.0

    uid : 13212332764453855395

    ctf/tilt_A : [0. 0.]

    ctf/exp_group_id : 0

    ctf/trefoil_A : [0. 0.]

    ctf/accel_kv : 300.0

    alignments3D/split : 1

    blob/psize_A : 1.1

    ctf/tetra_A : [0. 0. 0. 0.]

    alignments3D/pose_ess : 0.0

    alignments3D/class_posterior : 1.0

    ctf/scale_const : 1.0

    alignments3D/cross_cor : 363.1875

    ctf/df_angle_rad : 0.23068808

    alignments3D/class : 0

    alignments3D/error : 47287.492

    ctf/shift_A : [0. 0.]

    ctf/amp_contrast : 0.1

    alignments3D/slice_pow : 161.43134

    alignments3D/shift : [-10.9375  -3.0625]

    alignments3D/alpha_min : 0.0

    ctf/scale : 1.0

    ctf/anisomag : [0. 0. 0. 0.]

    alignments3D/alpha : 1.1248977

    blob/idx : 0

    alignments3D/weight : 0.0

    alignments3D/resid_pow : 47287.492

    alignments3D/pose : [-1.4761277  -2.738375   -0.95019156]

    ctf/bfactor : 0.0

    ctf/df1_A : 28205.97


In the above example you'll note: Data sign is: -1 : "light-on-dark" relion standard!

* This means that you're good to directly transfer particle to RELION without first inverting the data sign (multiplying by -1) 

 
### Example (v2)

1. Load the isecc module
```
   module load isecc/current
```
 
2. Run the `dump_cs_parameters_v2.py` script

   * You want to run it on the final `_particles.cs` file from your refinement. I.e., `cryosparc_P3_J88_007_particles.cs`

   * Find this file in `/storage/cryosparc/{PSU_ID}/{ProjectNumber}/{JobNumber}/`

   * This will dump EVERY parameter for the first two particles in the dataset. Useful for debugging.

   * If a value is 0, it probably hasn’t been determined yet.

```
    /opt/python/isecc/bin/python3.5 /opt/isecc/current/dump_cs_parameters_v2.py J88/cryosparc_P3_J88_007_particles.cs
```
 

    Dumping parameters from input:

     

    Fields are: {'blob/shape': (dtype(('<u4', (2,))), 151), 'alignments3D/resid_pow': (dtype('float32'), 310), 'ctf/phase_shift_rad': (dtype('float32'), 202), 'alignments3D/image_pow': (dtype('float32'), 318), 'ctf/accel_kv': (dtype('float32'), 178), 'alignments3D/class_ess': (dtype('float32'), 354), 'ctf/df_angle_rad': (dtype('float32'), 198), 'ctf/cs_mm': (dtype('float32'), 182), 'ctf/trefoil_A': (dtype(('<f4', (2,))), 230), 'ctf/exp_group_id': (dtype('uint32'), 174), 'alignments3D/slice_pow': (dtype('float32'), 314), 'alignments3D/shift': (dtype(('<f4', (2,))), 278), 'ctf/amp_contrast': (dtype('float32'), 186), 'ctf/tetra_A': (dtype(('<f4', (4,))), 238), 'ctf/df2_A': (dtype('float32'), 194), 'alignments3D/class': (dtype('uint32'), 350), 'alignments3D/alpha_min': (dtype('float32'), 330), 'uid': (dtype('uint64'), 0), 'alignments3D/error': (dtype('float32'), 302), 'ctf/df1_A': (dtype('float32'), 190), 'ctf/tilt_A': (dtype(('<f4', (2,))), 222), 'ctf/anisomag': (dtype(('<f4', (4,))), 254), 'blob/path': (dtype('S139'), 8), 'alignments3D/pose': (dtype(('<f4', (3,))), 286), 'blob/idx': (dtype('uint32'), 147), 'alignments3D/error_min': (dtype('float32'), 306), 'alignments3D/weight': (dtype('float32'), 334), 'alignments3D/cross_cor': (dtype('float32'), 322), 'alignments3D/shift_ess': (dtype('float32'), 342), 'blob/psize_A': (dtype('float32'), 159), 'blob/sign': (dtype('float32'), 163), 'ctf/scale_const': (dtype('float32'), 210), 'alignments3D/psize_A': (dtype('float32'), 298), 'alignments3D/pose_ess': (dtype('float32'), 338), 'alignments3D/class_posterior': (dtype('float32'), 346), 'ctf/shift_A': (dtype(('<f4', (2,))), 214), 'ctf/scale': (dtype('float32'), 206), 'alignments3D/alpha': (dtype('float32'), 326), 'ctf/type': (dtype('S7'), 167), 'ctf/bfactor': (dtype('float32'), 270), 'alignments3D/split': (dtype('uint32'), 274)} 

    blob/shape : [400 400] [THIS IS THE BOX SIZE (particles)]

    alignments3D/resid_pow : 0.0       [machine-learning stuff]

    ctf/phase_shift_rad : 0.0

    alignments3D/image_pow : 23592.13  [machine-learning stuff]

    ctf/accel_kv : 300.0 [Accelerating voltage]

    alignments3D/class_ess : 1.0

    ctf/df_angle_rad : -0.08821642     [Astigmatism?]

    ctf/cs_mm : 0.05     [Spherical Aberration. Technically a higher-order aberration]

    ctf/trefoil_A : [0. 0.]     [Trefoil: A higher-order aberration]

    ctf/exp_group_id : 0

    alignments3D/slice_pow : 216.57971        [machine-learning stuff]

    alignments3D/shift : [16.9375  8.4375]    [Particle center in x, y]

    ctf/amp_contrast : 0.1      [Amplitude contrast]

    ctf/tetra_A : [0. 0. 0. 0.] [Tetrafoil: A higher-order aberration]

    ctf/df2_A : 27201.469       [Equivalent of rlnDefocusU or V]

    alignments3D/class : 0

    alignments3D/alpha_min : 1.0751625 [machine-learning stuff]

    uid : 8396371669596740382

    alignments3D/error : 23342.994     [machine-learning stuff]

    ctf/df1_A : 29568.672       [Equivalent of rlnDefocusU or V]

    ctf/tilt_A : [0. 0.]        

    ctf/anisomag : [0. 0. 0. 0.] [Magnification Anisotropy: A higher-order aberration]

    blob/path : b'J11/extract/16503796050254796227_FoilHole_25730830_Data_25731531_25731532_20191025_1351_Fractions_patch_aligned_doseweighted_particles.mrc'

           [Particle image name. Also tells you rigid, patch, or local motion correction]

    alignments3D/pose : [-1.770652   1.0413538 -1.6935148]  [Refined particle orientation: Axis-angle format, NOT eulers]

    blob/idx : 1

    alignments3D/error_min : 0.0       [machine-learning stuff]

    alignments3D/weight : 0.0          [machine-learning stuff]

    alignments3D/cross_cor : 465.7168  [machine-learning stuff]    

    alignments3D/shift_ess : 0.0       [machine-learning stuff]

    blob/psize_A : 2.2   [THIS IS THE PIXEL SIZE (for the particles)]

    blob/sign : -1.0     [Dark-on-light or light-on-dark. Relion is picky; cryoSPARC allows either]

    ctf/scale_const : 1.0

    alignments3D/psize_A : 2.2  [THIS IS THE PIXEL SIZE USED TO REFINE (i.e., on-the-fly downsampling)]

    alignments3D/pose_ess : 0.0        [machine-learning stuff]

    alignments3D/class_posterior : 1.0

    ctf/shift_A : [0. 0.]

    ctf/scale : 1.0

    alignments3D/alpha : 1.0

    ctf/type : b'spline'

    ctf/bfactor : 0.0

    alignments3D/split : 1

