### Intro
* **Note:** this is different than Hyunwook Lee's approach
* The ISECC approach bases the symbreak off a selected subparticle 3D class

### The program
```
ISECC_symbreak.py
```

### Usage:
```
module load isecc/current

/opt/python/isecc/bin/python3.5 /opt/isecc/current/ISECC_symbreak.py --particle_file PARTICLE_FILE --subparticle_file SUBPARTICLE_FILE
```

Where SUBPARTICLE_FILE is a star file containing your 3D classified subparticles (ALL OF THEM), and PARTICLE_FILE is the star file that you used to generate your subparticles.

You then select only the classes you care about with --class during `relion_reconstruct`

### Outputs:

A star file that you can reconstruct using `relion_reconstruct`

**CRITICAL NOTES:**
    You'll have to delete the "bonus" metadata item headers that ISECC introduced
```
            _rlnImageOriginalName #17 
            _rlnCustomUID #18 
            _rlnCustomVertexGroup #19 
            _rlnCustomOriginXYZAngstWrtParticleCenter #20 
            _rlnCustomRelativePose #21 
```
You may have to fix or add the `rlnImageSize` item in the header
```
            _rlnImageSize #7
```
Currently hardcoded to only work with `--fullexpand`
* I.e., you MUST have 60 subparticles per particle

### Make both halfmaps for a selected class:

Halfmap 1

    relion_reconstruct --i symbreak.star --o symbreak_it025_half1_class006_unfil.mrc --ctf --sym c1 --class 6 --subset 1

Halfmap 2

    relion_reconstruct --i symbreak.star --o symbreak_it025_half2_class006_unfil.mrc --ctf --sym c1 --class 6 --subset 2

Fullmap (filtered to 3Å)

    relion_reconstruct --i symbreak.star --o symbreak_it025_class006.mrc --ctf --sym c1 --class 6 --maxres 3

 
### Resolution Estimate:

* Use your non-filtered symbreak_it025_classXXX.mrc to make a mask in RELION
* Postprocess as usual in RELION, using your unfiltered halfmaps as input.


### When to use:
Use this program only after:
1. You have created subparticles in ISECC 
2. You have run 3D classification in relion 3.1+


### Examples:
#### Enterovirus + Fab

* Approximately 50% saturation of available binding sites
* No clash between symmetry-related Fab
* Symbreak enriches Fab density at circled location for easier build

![image](https://user-images.githubusercontent.com/108423095/176720596-d87cb178-0dde-4b92-ba8c-b8f1616c3f21.png)
