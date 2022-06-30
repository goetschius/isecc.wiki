### General Note
--- 
These instructions are for a dataset that is ready for `ISECC` and has gone through `local motion correction` and a `homogeneous refinement`. If you are using these instructions for general transfers and did not do `local motion correction`, when that is called below you will use your extract job, make sure to check how these files are called so you are using the correct verbage. If you want to move particles to `relion` before a `homogeneous refinement` you can use the `particles_selected.cs` and corresponding `passthrough_particles_selected.cs` file from a `2D selection` job, or you can use the particles directly from your extraction job (`particles.cs` and `passtrough_particles.cs`). Please pay attention for the first part of these instructions you will need to use a local motion or an extraction job. For the second half of these instructions you will be using a `homogeneous refinement`, `2D selection`, or `extraction job`. 

### Steps
---

1. Make a directory for your RELION project. Usually within /storage/my_userid/
```
  mkdir Relion_Directory

  cd Relion_Directory
```
 
2. Go to `cryosparc` and find the number of the extract or the local motion job you used for the refinement, we will need to make these files accessible (Note: If you are taking these outputs from an extract job replace localmotioncorrected with extract)

    * For local motion

       * `mkdir J##`

       * `mkdir J##/localmotioncorrected`

       * `cd J##/localmotioncorrected`

    * For extract 

       * [_**You’d better have a really good reason for not doing localmotioncorrection!!!**_]

       * `mkdir J##`

       * `mkdir J##/extract`

       * `cd J##/extract`

3. Make symbolic links to the `cryosparc` particle files within your `relion` project directory (make sure to include period). (Note: If you are taking these outputs from an extract job replace localmotioncorrected with extract)

   * For local motion

       * `ln -s /storage/cryosparc/user/P#/J##/localmotioncorrected/*.mrc . `

    * For extract

       * `ln -s /storage/cryosparc/user/P#/J##/extract/*.mrc . `

4. Change your symbolic links to have a `.mrcs` suffix instead of `.mrc`. RELION is picky about this

    * `for file in $(ls); do mv $file ${file}s; done `

    * `cd ../.. `
 
5. Now we need to make a `.star` file from our `.cs` file of our refinement job in `cryosparc`, you need to find the P# and J## of the refinement as well as the final iteration number ###. You will supply the `particles.cs` file as well as the `passthrough.cs` file, then the `output.star` you want to create followed by the box size used for refinement (if you on-the-fly down sampled make sure you use the down sampled value here!)

    * `module load pyem`

    * `csparc2star.py /storage/cryosparc/user/P#/J##/cryosparc_P#_J#_###_particles.cs /storage/cryosparc/user/P#/J##/P#_J#_passthrough_particles.cs cryosparc_P#_J#_###_particles.star --boxsize 700`
 
6. Just as before we changed the suffix of our image stacks to .mrcs we need to now change this in the star file (Note: If you are taking these outputs from an extract job instead of a local motion job replace local_aligned.mrc with particles.mrc for extract)

    * For local motion

       * `vim cryosparc_P#_J#_###_particles.star`

       * `:%s/local_aligned.mrc /local_aligned.mrcs /g `

       * `:wq`

     * For extract

       * `vim cryosparc_P#_J#_###_particles.star`

       * `:%s/particles.mrc /particles.mrcs /g`

       * `:wq `

7.  Now we need to convert the .star file we created from a `RELION/3.0` file to a `RELION/3.1` file as well as change the sign – cryoSPARC uses dark-on-light while RELION uses light-on-dark

    * `module list`

     **Note:** If you're uncertain of your data's sign, use `dump_cs_parameters.py`. Instructions are [here](https://github.com/goetschius/isecc/wiki/Dump-cryoSPARC-Parameters).

     **Dan note:** PLEASE use `dump_cs_parameters.py` to check this. It will greatly reduce your frustration.

8. Check to see which version of relion is loaded, pyem might load relion/3.0.7 which we do not want!

    * If dump cs parameters says: Data sign is: -1 : "dark-on-light" `cryosparc` standard!

        * `module unload relion/3.0.7`

        * `module load relion/4.0beta3/11.2 [or 11.4, etc]`

        * `relion_image_handler --i cryosparc_P#_J#_###_particles.star --o invert --multiply_constant -1`

     * If dump cs parameters says: Data sign is: -1 : "light-on-dark" `relion` standard!

       * `module unload relion/3.0.7`

       * `module load relion/4.0beta3/11.2 [or 11.4, etc]`

       * `relion_convert_star --i cryosparc_P#_J#_###_particles.star --o cryosparc_P#_J#_###_particles_convert.star`

      **Dan note:** I have changed the above command (now `relion_convert_star`) to avoid wasting disk space if you don't have to flip the sign

9. Now we are ready to run ISECC subparticle extraction – follow the instructions [here](https://github.com/goetschius/isecc/wiki/Subparticle-Extraction).

10. Input star file will be: `cryosparc_P#_J#_###_particles_invert.star` OR `cryosparc_P#_J#_###_particles_convert.star`

11. Vector: you will determine this from the csparc refinement map, make sure to coordinate center your map first!