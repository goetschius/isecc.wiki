<h3 id="SubparticlerefinementinRELION/3.1-Exampleforpapillomaviruscapsomersubparticles"><u>Example for papillomavirus capsomer subparticles</u></h3><blockquote><p>Note:
 subparticles were made with --subpart_box 300, --roi fullexpand was 
used for hexavalent capsomers, --roi fivefold was used for pentavalent 
capsomers</p></blockquote><p><u><strong>I/O Tab</strong></u></p><div class="table-wrap">

RELION Option | HPV Hexavalent Capsomer | HPV Pentavalent Capsomer
-- | -- | --
Input images STAR file: | fullexpand_subparticles/fullexpand_20200916_1513/fullexpand_subpart_PRIOR.star | fivefold_subparticles/fivefold_20200916_1513/fivefold_subpart_PRIOR.star
Continue from here: |   |  
Reference map: | fullexpand_subparticles/fullexpand_20200916_1513/fullexpand_initialmodel_c1.mrc | fivefold_subparticles/fivefold_20200916_1513/fivefold_initialmodel_c5.mrc
Reference mask (optional): |   |  

</div>

<p><u><strong>Reference</strong></u></p><div class="table-wrap">

RELION Option | HPV Hexavalent Capsomer | HPV Pentavalent Capsomer
-- | -- | --
Ref. map is on absolute greyscale? | Yes | Yes
Initial low-pass filter (A) | 20 | 20
Symmetry | C1 | C5

</div>

<p><u><strong>CTF</strong></u></p><div class="table-wrap">

RELION Option | HPV Hexavalent Capsomer | HPV Pentavalent Capsomer
-- | -- | --
Do CTF-correction? | Yes | Yes
Has reference been CTF-corrected? | Yes | Yes
Ignore CTFs until first peak? | No | No

</div>

<p><u><strong>Optimisation</strong></u></p><div class="table-wrap">

RELION Option | HPV Hexavalent Capsomer | HPV Pentavalent Capsomer
-- | -- | --
Mask diameter (A) | 200 | 200
Mask individual particles with zeros? | Yes | Yes
Use solvent-flattened FSCs? | No | No

</div>

<p><u><strong>Auto-Sampling</strong></u></p><div class="table-wrap">

RELION Option | HPV Hexavalent Capsomer | HPV Pentavalent Capsomer
-- | -- | --
Initial angular sampling: | 0.9 degrees | 0.9 degrees
Initial offset range (pix): | 3 | 3
Initial offset step (pix): | 1 | 1
Local searches from auto-sampling: | 0.9 degrees | 0.9 degrees
Use finer angular sampling faster? | No | No

</div>

<p><u><strong>Helix</strong></u></p><div class="table-wrap">

RELION Option | HPV Hexavalent Capsomer | HPV Pentavalent Capsomer
-- | -- | --
Do helical reconstruction? | No | No

</div>

<p><u><strong>Compute</strong></u></p><div class="table-wrap">

RELION Option | HPV Hexavalent Capsomer | HPV Pentavalent Capsomer
-- | -- | --
Use parallel disc I/O? | Yes | Yes
Number pooled particles: | 100 | 100
Skip padding? | No | No
Skip gridding? | No | No
Pre-read all particles into RAM? | No | No
Copy particles to scratch directory: | /scratch/user/ | /scratch/user/
Combine iterations through disc? | No | No
Use GPU acceleration? | Yes | Yes
Which GPUs to use? |   |  

</div>

<p><u><strong>Running</strong></u></p><div class="table-wrap">

RELION Option | HPV Hexavalent Capsomer | HPV Pentavalent Capsomer
-- | -- | --
Number of MPI procs: | 3 | 3
Number of threads: | 1 | 1
Submit to queue? | No | No
Additional arguments: | --dont_check_norm --sigma_ang 1.5 | --dont_check_norm --sigma_ang 1.5

</div>