**I strongly recommend that you DO NOT use this script— the version history is a nightmare, and if you don’t follow the assumptions precisely, you’re asking for trouble.**

Instead, please recombine in Chimera after fitting to a consensus (i.e., poorer resolution) map.

You’ll need to use the vop maximum command in Chimera.

See: https://discuss.cryosparc.com/t/how-to-combine-two-local-refined-maps-of-two-parts-from-one-protein-into-one-map-in-cryosparc/6257


***
The below is maintained purely for historical reasons:

***



The current version of the script will only work _if you made pentavalent and hexavalent subparticles_ (ie. papillomavirus or polyomavirus)

1. First we need to load ISECC
```
module load isecc/current
```
2. Now we can run the script

   * We need to make sure we have a copy of the script (eventually this will be added into the isecc/current module) the current copy is `ISECC_recombine_v2.py`

   * We will need the vectors we used to make our subparticles initially for `--pentavalent_vector` and `--hexavalent_vector`

   * We need to assign the output_box size (make sure this is big enough to fit all the subvolumes or the program will crash - if subparticles were 300 box size, 800 should work fine)

   * We need to give the path to the subparticle refinement maps - use the postprocess maps for `--pentavalent` and `--hexavalent`

   * We need to supply the pixel size in angstroms `--angpix`

   * We need to supply an output file name for the recombined map
```
       /opt/python/isecc/bin/python3.5 /opt/isecc/current/ISECC_recombine_v2.py --pentavalent_vector 0 142.14 230 --hexavalent_vector 85 65 245 --output_box 800 --pentavalent ../PostProcess/Pentavalent/postprocess.mrc --hexavalent ../PostProcess/Hexavalent/postprocess.mrc --angpix 1.1 --output MmuPV1IcosRecombine.mrc
```
