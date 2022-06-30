### The command (TL;DR)
```
module load isecc/current
module load relion
/opt/python/isecc/bin/python3.5 /opt/isecc/current/ISECC_star_subparticle_extract.py my_input.star --roi threefold --vector 63.794 0 167 --subpart_box 200 --supersym I1 --testmode true
```

---
### Extracting your subparticles
    Load ISECC from /opt
    Supply the following arguments:
        Input star file (must be RELION/3.1 format)
        Region of interest (fivefold, threefold, twofold, or fullexpand)
        Vector
        Subparticle box size
        Symmetry you refined with (I1)
        Run with --testmode true to check your parameters!

---
### Determining your vector
1. Open in Chimera, center your map
2. (You want your origin index to NOT be 0)

![image](https://user-images.githubusercontent.com/108423095/176713963-cff23fc8-0676-4d3b-b8b1-a09a0c50614b.png)

3. Open Volume Tracer

![image](https://user-images.githubusercontent.com/108423095/176714051-c823bb03-24ea-4fe8-8661-6b207c787e5c.png)

4. **Place marker** centered within your density. (Within this ASU)

![image](https://user-images.githubusercontent.com/108423095/176714127-faa6a113-9ff8-4e76-a5f1-f4953487ce63.png)

5. Open the chimera commandline.
6. With your yellow marker selected, type: `getcrd sel`

![image](https://user-images.githubusercontent.com/108423095/176714503-ee5d6a41-56c4-4fec-a4fe-5bd32961992b.png)

7. This is your vector.
---

 
### For ‘special’ vectors:

    FIVEFOLD:  x,y,z should be in the ratio 0     : 0.618 : 1
    THREEFOLD: x,y,z should be in the ratio 0.382 : 0     : 1
    TWOFOLD:   x,y,z should be in the ratio 0     : 0     : 1

 

(I run a check within ISECC, but never rely on software if you can help it!)

#### **_!!!Please idealize your vector!!!_**

i.e., for fivefold, multiply your z by 0.618 to get y

Example:

` $ /opt/python/isecc/bin/python3.5 /opt/isecc/current/ISECC_star_subparticle_extract.py my_input.star --roi threefold --vector 63.794 0 167 --fudge 1.05 --subpart_box 260 --supersym I1 --testmode true `

    Initializing.

      Note: Sign of local defocus adjustment has been corrected as of 20 Dec 2019.

    Threefolds are tricky. Ensure that [ 63.794   0.    167.   ] is the vector you want.


    Running checkVector

    Vector is valid for roi threefold and symmetry I1 

      Note: Batch mode will be used to speed subparticle generation in relion.

      Note: Requested batch size is 3000 

     
    Making nearest-vertex assignments for all symops.

    Vertex assignments complete!

      Applying symmetry rotation 1.000 +0.000i +0.000j +0.000k   ( 1 of 20 ) ( 3f01 )

      Applying symmetry rotation 0.000 +1.000i +0.000j +0.000k   ( 2 of 20 ) ( 3f02 )

      Applying symmetry rotation 0.809 -0.500i +0.000j +0.309k   ( 3 of 20 ) ( 3f03 )

      Applying symmetry rotation -0.309 +0.809i +0.000j -0.500k   ( 4 of 20 ) ( 3f04 )

      Applying symmetry rotation 0.309 +0.809i +0.000j -0.500k   ( 5 of 20 ) ( 3f05 )

      Applying symmetry rotation 0.809 +0.500i +0.000j -0.309k   ( 6 of 20 ) ( 3f06 )

      Applying symmetry rotation -0.500 +0.809i +0.309j +0.000k   ( 7 of 20 ) ( 3f07 )

      Applying symmetry rotation 0.500 +0.809i +0.309j +0.000k   ( 8 of 20 ) ( 3f08 )

      Applying symmetry rotation 0.500 +0.809i -0.309j +0.000k   ( 9 of 20 ) ( 3f09 )

      Applying symmetry rotation 0.809 +0.309i -0.500j +0.000k   ( 10 of 20 ) ( 3f10 )

      Applying symmetry rotation 0.809 +0.309i +0.500j +0.000k   ( 11 of 20 ) ( 3f11 )

      Applying symmetry rotation 0.809 -0.309i -0.500j +0.000k   ( 12 of 20 ) ( 3f12 )

      Applying symmetry rotation 0.809 -0.309i +0.500j +0.000k   ( 13 of 20 ) ( 3f13 )

      Applying symmetry rotation -0.500 +0.809i -0.309j +0.000k   ( 14 of 20 ) ( 3f14 )

      Applying symmetry rotation 0.000 +0.809i +0.500j -0.309k   ( 15 of 20 ) ( 3f15 )

      Applying symmetry rotation 0.500 +0.500i +0.500j -0.500k   ( 16 of 20 ) ( 3f16 )

      Applying symmetry rotation 0.809 +0.000i +0.309j -0.500k   ( 17 of 20 ) ( 3f17 )

      Applying symmetry rotation 0.809 -0.500i +0.000j -0.309k   ( 18 of 20 ) ( 3f18 )

      Applying symmetry rotation 0.809 +0.500i +0.000j +0.309k   ( 19 of 20 ) ( 3f19 )

      Applying symmetry rotation -0.500 +0.500i -0.500j -0.500k   ( 20 of 20 ) ( 3f20 ) 

     
    Wrote threefoldsubparticle_alignments.star

     
    Subparticle centers and orientations have successfully been defined in star 3.1 format.
    

    WARNING! Please verify that you refined with I1 symmetry

      Note: Test Mode selected. Will only generate ~10k subparticles so you can check initial model.
    
    Executing command: head -n10099 threefoldsubparticle_alignments.star > threefoldsubparticle_alignments_abbrev.star

    Executing command: relion_stack_create --i threefoldsubparticle_alignments_abbrev.star --o threefold --apply_rounded_offsets_only --split_per_micrograph > /dev/null

      NOTE: This will take some time...

                 ...isn't it a nice day for a bike ride?    

     + WARNING: will ignore (but maintain) values for the unknown label: rlnCustomUID

     + WARNING: will ignore (but maintain) values for the unknown label: rlnCustomVertexGroup

     + WARNING: will ignore (but maintain) values for the unknown label: rlnCustomOriginXYZAngstWrtParticleCenter

     + WARNING: will ignore (but maintain) values for the unknown label: rlnCustomRelativePose    

    Executing command: relion_image_handler --i threefold.star --o subpart --new_box 260

     + WARNING: will ignore (but maintain) values for the unknown label: rlnCustomUID

     + WARNING: will ignore (but maintain) values for the unknown label: rlnCustomVertexGroup

     + WARNING: will ignore (but maintain) values for the unknown label: rlnCustomOriginXYZAngstWrtParticleCenter

     + WARNING: will ignore (but maintain) values for the unknown label: rlnCustomRelativePose

    NOTE: the input (--i) is a STAR file but the output (--o) does not have .mrcs extension. The output is treated as a suffix, not a path.

      17/  17 sec ............................................................~~(,_,">

     Written out new STAR file: threefold_subpart.star

    Executing command: rm threefold_subparticles/threefold_20200915_1621/Micrographs/batch??????.mrcs

    Executing command: head -n10000 threefold_subpart.star > threefold_initialmodel.star
    
    Generating initial model

    Executing command: relion_reconstruct --i threefold_initialmodel.star --o threefold_initialmodel_c3.mrc --ctf --maxres 10 --sym c3      

     + WARNING: will ignore (but maintain) values for the unknown label: rlnCustomUID

     + WARNING: will ignore (but maintain) values for the unknown label: rlnCustomVertexGroup

     + WARNING: will ignore (but maintain) values for the unknown label: rlnCustomOriginXYZAngstWrtParticleCenter

     + WARNING: will ignore (but maintain) values for the unknown label: rlnCustomRelativePose

     + Taking data dimensions from the first optics group: 2

     + Taking angpix from the first optics group: 1.1

     + Back-projecting all images ...

      26/  26 sec ............................................................~~(,_,">

     + Starting the reconstruction ...

     + Done! Written output map in: threefold_initialmodel_c3.mrc
    

    Executing command: cp threefold_subpart.star threefold_subpart_PRIOR.star

    Executing command: sed -i 's/_rlnAnglePsi/_rlnAnglePsiPrior/g' threefold_subpart_PRIOR.star

    Executing command: sed -i 's/_rlnAngleRot/_rlnAngleRotPrior/g' threefold_subpart_PRIOR.star

    Executing command: sed -i 's/_rlnAngleTilt/_rlnAngleTiltPrior/g' threefold_subpart_PRIOR.star

    Executing command: sed -i 's/_rlnOriginX/_rlnOriginXPrior/g' threefold_subpart_PRIOR.star

    Executing command: sed -i 's/_rlnOriginY/_rlnOriginYPrior/g' threefold_subpart_PRIOR.star 
     

      NOTE: Moving files to output directory: threefold_subparticles/threefold_20200915_1621/

     
    Success!


### Known bugs
---
    Bug001: Fails to create subparticles (2020.Sept.18)
        Symptom:
            Error along the lines of "Out of space" from relion, but you have plenty of space on disk
            the subdirectory fullexpand_subparticles/fullexpand_20200918_0956/Micrographs was not created
            Instead you have a fullexpand_subparticles/fullexpand_20200918_0956/Micrographs.mrcs file (or similar)
        Underlying problem:
            The _rlnImageName field in your input star is much shorter than anticipated. 
                for example,  000025@Particles/0024_new_particles_autopick.mrcs
            When ISECC tries to make the _rlnMicrographName field, it can't fit into the array
                Instead, it gets cropped to the length of the input star file _rlnImageName
        Workaround:
            Open your input star file, and pad the first entry's _rlnImageName with extra zeros
                for example, 000025@Particles/0024_new_particles_autopick.mrcs
                becomes 0000000000000000000000000000000025@Particles/0024_new_particles_autopick.mrcs
            Hacky, but effective. 
        Bug status:
            Rare. Not planning to fix.
            Proper fix would require manually setting the dtype of the field from the default produced during 

                 my_ndarray = np.asarray( stardata, order='C' )

    Bug002: [Placeholder]