__These scripts accomplish both diameter variation analysis, and inter-capsomer distance deviations.__

**Note**: These scripts only work for papillomavirus and polyomavirus.

1. First we need to load the current version of ISECC

    `module load isecc/current`

2. Next we need to make a folder for this analysis, typically this folder will be made within the relion directory

    `mkdir Evaluate_Motions`

    `cd Evaluate_Motions`

3. We need to copy the current version of this script to the folder (eventually this will be added to the ISECC module), the current version is ISECC_local_motions.2020.9.21.1.py

4.  Then we can run the script, you will use the final run_data.star for the pentavalent and hexavalent Refine3D jobs (Note: if you had to continue the job this will be the run_ct##_data.star), we will direct the output to a .txt file

    `/opt/python/isecc/bin/python3.5 ISECC_local_motions.2020.9.21.1.py --pentavalent ../Refine3D/Pentavalent/run_data.star --hexavalent ../Refine3D/Hexavalent/run_data.star > 21Sep2020_output.txt`

5. We now have analyzed all of the data, but we need to parse it into separate files of just the ratio values in order to make our graphs. To do this we will need to determine which column the value we want is in and print only that value to a new .txt file with the naming of the date followed by the suffix below (this naming will be important in the next step)

     * This will print the diameter raw values

        * `grep 'Polar' output9_21.txt | awk '{print $9}' > 21Sep2020_diameters.txt`

     * This will print the Twofold-hex inter-capsomer raw values

        * `grep 'Twofold-hex' output9_21.txt | awk '{print $9}' > 21Sep2020_intercapsomer_2f.txt`

     * This will print the Threefold-hex inter-capsomer raw values

        * `grep 'Threefold-hex' output9_21.txt | awk '{print $9}' > 21Sep2020_intercapsomer_3f.txt`

     * This will print the Fivefold-pent inter-capsomer raw values

        * `grep 'Fivefold-pent' output9_21.txt | awk '{print $9}' > 21Sep2020_intercapsomer_5f.txt`

     * This will print the Fivefold-hex inter-capsomer raw values

        * `grep 'Fivefold-hex' output9_21.txt | awk '{print $9}' > 21Sep2020_intercapsomer_5fa.txt`

6.  Now that we have all of our raw data values in their respective files we can edit the make histogram script. You will need to make a copy of the current version of the script into the Evaluate_Motions folder with today's date

    `cp /storage/sxh739/MmuPV1_Blocks_Final/Evaluate_Motions/make_histogram_intercapsomer_26Aug2020_3digits.py make_histogram_intercapsomer_21Sep2020_3digits.py`

7. Now we need to edit the script to call in the proper files, vim the file and look for where it calls the files there should be 5 places with the same naming and different dates: 

        26Aug2020_diameters.txt, 26Aug2020_intercapsomer_2f.txt, 26Aug2020_intercapsomer_3f.txt, 26Aug2020_intercapsomer_5f.txt, 26Aug2020_intercapsomer_5fa.txt

    ```
    vim make_histogram_intercapsomer_21Sep2020_3digits.py
       :%s/26Aug2020/21Sep2020/g
       :wq
    ```

8. Now we can run an initial run of each of these and it will make a histogram for each.

    `/opt/python/isecc/bin/python3.5 make_histogram_intercapsomer_21Sep2020_3digits.py --geometry diameters`

    `/opt/python/isecc/bin/python3.5 make_histogram_intercapsomer_21Sep2020_3digits.py --geometry twofold-hex`

    `/opt/python/isecc/bin/python3.5 make_histogram_intercapsomer_21Sep2020_3digits.py --geometry threefold-hex`

    `/opt/python/isecc/bin/python3.5 make_histogram_intercapsomer_21Sep2020_3digits.py --geometry fivefold-hex`

    `/opt/python/isecc/bin/python3.5 make_histogram_intercapsomer_21Sep2020_3digits.py --geometry fivefold-pent`

9. Now look at each of these plots, if you need to make adjustments you will need to vim the make_histograms script and adjust your x, and y values you can also adjust the bins. Just be sure to play around in a copy of the script!