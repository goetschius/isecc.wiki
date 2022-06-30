### When to use

* You created your subparticles in ISECC
* You used the `--fullexpand` parameter
    * DOES NOT WORK with `--fivefold`, `--threefold`, or `--twofold`
    * If this analysis is important to you, you MUST offset your vector a bit and use `--fullexpand`
* You've done Class3D in RELION/3.1
* You have not discarded any subparticles with a select job (etc.)

### Examples

See [here](Correlated Classification Examples)

### Observations

* The requested number of classes MATTERS ALOT
* For a Fab with threefold symmetry-clash, requesting 6 classes results in:
    * The **first state** split into 2 classes @ 22 and 7.5%
    * The **second state** split into 2 classes @ 20.5 and 6%
    * The **third state** (desired) present @ 20.8%
    * The last class represented a mix of states 2 and 3 at 23%
    * This is clearly a problem.
* After seeing that only 3 distinct states were identified, classification was repeated into 3 classes only
    * `Class3D/job006/run_it075_class001.mrc`  0.333409
    * `Class3D/job006/run_it075_class002.mrc`  0.333495
    * `Class3D/job006/run_it075_class003.mrc`  0.333096
    * This is much more realistic!

### The command
```
module load isecc
/opt/python/isecc/bin/python3.5 ISECC_correlated_classification.2020.09.10.3.py --starfile testfile.star --occupied_class 3  > correlated_classification.log 
```
where `--occupied_class 3` is the 3D class corresponding to the occupied state

**NOTE:** If multiply classes are occupied, all you need to do is change the class number to a shared value, say, "999". Use `awk`. Then you can carry on as normal.

**Example:** class 2 and 3 are occupied; class 1 and 4 are not.
```
awk 'NF!=25 {print}' ../Class3D/job004/run_it050_data.star > ../Class3D/job004/run_it050_data_mod.star

awk 'NF==25 && $13==3 {$13='9'; print}' ../Class3D/job004/run_it050_data.star >> ../Class3D/job004/run_it050_data_mod.star

awk 'NF==25 && $13==2 {$13='9'; print}' ../Class3D/job004/run_it050_data.star >> ../Class3D/job004/run_it050_data_mod.star

awk 'NF==25 && $13==1 {print}' ../Class3D/job004/run_it050_data.star >> ../Class3D/job004/run_it050_data_mod.star

awk 'NF==25 && $13==4 {print}' ../Class3D/job004/run_it050_data.star >> ../Class3D/job004/run_it050_data_mod.star
```
The first command grabs the header (In this example, there are 25 fields in the data lines) and throws it into the `_mod.star` file

The next two commands turn all entries in class 2 or 3 (`rlnClassNumber #13`) into class 9, adds them to `_mod.star`

The final two commands  grab the remaining classes (1 and 4) and appends them to `_mod.star`

You can them carry on as usual, with class 9 as your occupied class number.

### Example output (for a single particle)

    10 meet RDF conditions for particle 00462
    60 subparticles will be analysed for particle 00462
    GEOM-2F_EMPTY  21
    GEOM-2F_MONO   8
    GEOM-2F_FULL   1
    GEOM-3F_EMPTY  10
    GEOM-3F_MONO   10
    GEOM-3F_DI     0
    GEOM-3F_FULL   0
    GEOM-5F_EMPTY  5
    GEOM-5F_MONO   4
    GEOM-5F_DI_cis 0
    GEOM-5F_DI_trans 3
    GEOM-5F_TRI_cis 0
    GEOM-5F_TRI_trans 0
    GEOM-5F_TETRA  0
    GEOM-5F_FULL   0
    RDF for current particle is: [100.7, 124.7, 124.7, 124.7, 137.1, 137.1, 137.1, 137.1, 167.3, 167.3, 167.3, 167.3, 169.1, 183.1, 184.9, 191.3, 220.6, 232.5, 232.5, 232.5, 232.5, 232.5, 239.1, 239.1, 239.6, 239.6, 263.1, 264.6, 264.6, 268.4, 269.5, 269.5, 270.1, 270.1, 295.5, 295.5, 296.2, 296.2, 301.3, 301.3, 316.4, 316.4, 318.9, 319.2, 319.2] 

For this example particle, 10/60 subparticles was of the occupied class.

The RDF (radial distribution function) was previously known as the "fingerprint." It describes the arrangement of Fab on the 60-available binding sites of the capsid.

The "GEOM" values are as follows:

    Twofold
    0 0     2F_EMPTY 
    0 1     2F_MONO
    1 1     2F_FULL

    Threefold
    0 0 0     3F_EMPTY
    0 0 1     3F_MONO
    0 1 1     3F_DI
    1 1 1     3F_FULL

    Fivefold (all cis)
    0 0 0 0 0    5F_EMPTY
    0 0 0 0 1    5F_MONO
    0 0 0 1 1    5F_DI-cis
    0 0 1 1 1    5F_TRI-cis
    0 1 1 1 1    5F_TETRA
    1 1 1 1 1    5F_FULL

    Fivefold (trans)
    0 0 1 0 1    5F_DI-trans
    1 1 0 1 0    5F_TRI-trans

This is a comprehensive description of the possible arrangements about a given symmetry axis.

### Dealing with your output
You redirected it to a log file, yes?

I'm working on a matplotlib script to visualize the data. Feel free to use awk/vim etc. and Excel in the meantime.

### Random tips
One-liner to get your subparticle:particle distribution
```
grep 'conditions for particle' correl_class_it045.txt | cut -f1 -d' ' | sort | uniq -c | sort -hk2
```
 
To get just the RDFs for graphing:

##### Get all the RDFs
```
grep 'RDF for current particle is' correl_class_it045.txt | cut -f6- -d' ' > 162705_RDFs.txt
```
##### Get rid of [ and ] in that file
```    
# vim the file
:%s/\[//g
:%s/\]//g

# remove commas
:%s/,//g

# Replace spaces with carriage return
:%s/ /\r/g

# Remove empty lines
:v/./d

# Save and quit
:wq
```
 

The theoretical, unbiased RDF can be generated by...

*Make a starfile containing only 60 subparticles, from a single particle
* Change the `rlnClassNumber` (or whatever) for all subparticles to a single value, i.e., "1". Use `awk`
* ...technically one subparticle needs to be a different class number, so change one of them to "2"
* Input this starfile when you run the usual command
```
/opt/python/isecc/bin/python3.5 ISECC_correlated_classification.2020.09.10.3.py --starfile single_particle.star --occupied_class 1  > single_particle.log
```
 
### Radial Distribution Functions
##### Unbiased sample (all sites occupied)

![image](https://user-images.githubusercontent.com/108423095/176744227-6c158990-d54f-4a1a-8f1b-89959aee9b03.png)

     X-axis is in Ångstroms

##### Experimental sample

![image](https://user-images.githubusercontent.com/108423095/176744437-5cd62e05-98be-4d4c-b70e-9128ee8fce18.png)

##### Experimental sample (normalized: divide by theoretical)

![image](https://user-images.githubusercontent.com/108423095/176744490-e78bcb39-5f3b-4fb3-83f8-fdc5292a47c2.png)

     Values > 1 are over-represented
     Values < 1 are under-represented

Example when multiple classes are occupied
For this example, classification was performed into 6 classes.
Looking at the .mrc files, we see the following.

    Class 1,2,3,4,6: occupied
    Class 5: unoccupied

So we want to throw classes 1,2,3,4,6 into a shared class. Let's make them class 9.
Make new file containing only the header

    cp ../Class3D/job005/run_it024_data.star ../Class3D/job005/run_it024_data_mod.star

`vim` the file and delete everything after the header. You can also just use `awk`

    vim ../Class3D/job005/run_it024_data_mod.star

In this case, our data lines had 26 fields. `rlnClassNumber` was field #13.

`awk` command to grab classes 1,2,3,4,6, set them to class 9, and append them to our new file

    awk 'NF==26 && $13!=5 {$13='9'; print}' ../Class3D/job005/run_it024_data.star >> ../Class3D/job005/run_it024_data_mod.star

`awk` command to grab class 5 as is and append it to the new file. **Required**.

    awk 'NF==26 && $13==5 {print}' ../Class3D/job005/run_it024_data.star >> ../Class3D/job005/run_it024_data_mod.star

You can then run the program as normal.

    /opt/python/isecc/bin/python3.5 ../ISECC_correlated_classification.2020.09.10.3.py --starfile ../Class3D/job005/run_it024_data_mod.star --occupied_class 9  > correl_class_it024.txt