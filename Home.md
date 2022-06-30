# Icosahedral Subparticle Extraction & Correlated Classification

### Programs:
* [Subparticle Extraction](https://github.com/goetschius/isecc/wiki/Subparticle-Extraction)
  * RELION/3.1 input
  * cryoSPARC input (LEGACY)
* Papillomavirus programs (T=7d viruses)
   * [Diameter analysis, intercapsomer deviations](https://github.com/goetschius/isecc/wiki/ISECC-Evaluate-Motions)
* [Symbreak](https://github.com/goetschius/isecc/wiki/Symbreak)
* [Correlated Classification](https://github.com/goetschius/isecc/wiki/Correlated-Classification)
* [Recombine](https://github.com/goetschius/isecc/wiki/Recombine)
* [dump_cs_parameters](https://github.com/goetschius/isecc/wiki/Dump-cryoSPARC-Parameters) 

### Local Refinement for subparticles in RELION/3.1
* Great for papillomavirus and polyomavirus
* [Tips, tricks, and examples](https://github.com/goetschius/isecc/wiki/Subparticle-refinement-in-RELION-3.1)

### 3D Classification for subparticles in RELION/3.1
* Great for partially saturated complexes, or symmetry-class
* [Tips, tricks, and examples](https://github.com/goetschius/isecc/wiki/Subparticle-Classification-(without-alignment))

### Special circumstances:
* Moving cryoSPARC particles to RELION/3.1
   * **_Avoid this if possible!_**
   * Your main concern is whether your data has the appropriate sign.
   * If you're gonna do it anyway, click [here](https://github.com/goetschius/isecc/wiki/Moving-cryoSPARC-particles-to-RELION)
   * Instead, I'd recommend re-extracting your cryoSPARC particles in RELION/3.1 and then polishing & doing CtfRefine.

### Common pipelines:
---
#### Subparticle Classification
 1. Icosahedral refinement
 2. Subparticle extraction
 3. Classification (without alignment)
 4. /optional/ **Correlated classification**
     1. Binding partners: Fab, recepter, etc.
     2. Is binding random or are there patterns?
     3. Example: CPV-Fab
 5. /optional/ **Symbreak**
     1. ISECC method uses a selected 3D class
     2. Run symbreak_match as a control

#### Local Subparticle Refinement
1. Icosahedral refinement
2. Subparticle extraction
3. Local refinement (uses PRIORs)
4. /optional/ **Recombine**
    1. Recombine subparticle maps into icosahedral capsid
5. /optional/ **Diameter analysis**
    1. Example: papillomavirus
6. /optional/ **Intercapsomer deviations**
    1. Example: papillomavirus

#### Symbreak (via ISECC)
1. See [Subparticle classification](https://github.com/goetschius/isecc/wiki#subparticle-classification)

#### Correlated Classification
1. See [Subparticle classification](https://github.com/goetschius/isecc/wiki#subparticle-classification)
