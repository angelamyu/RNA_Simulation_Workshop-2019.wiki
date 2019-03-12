We will do RNA secondary structure predictions using RNAstructure's Graphical User Interface (GUI). First we will make predictions without SHAPE-Seq reactivities and then with. We will go over how to make one and multiple structure predictions with `Fold`, `MaxExpect`, and `partition`+`stochastic` which are respectively Minimum Free Energy (MFE), Maximum Expected Accuracy (MEA), and statistical sampling methods. 

There are a lot of functionalities that the RNAstructure suite offers, including a web-server and command-line tools, that we are not going over in this 30 minutes hands-on session. I invite you to take a look when you have time: [RNAstructure homepage](https://rna.urmc.rochester.edu/RNAstructure.html)
 
### RNAstructure without SHAPE-Seq reactivities

1. Click on the 'File Manager' icon in the bottom left-side of the screen. Go to Tutorials -> secondary-structures -> RNAstructure
2. Double click `RNAstructureScript` and then click `Execute`. This will start the RNAstructure GUI. 
3. Click on the "Structure Prediction" tab and then click on "Single Sequence"
4. We will use the window that just popped up to do MFE and MEA predictions
   - Make sure "RNA" is selected and then select "Load from File" 
   - Click on "..." for the Sequence File line. Click on the "Files of Type:" drop down and select "Sequence Files (*.seq)". Navigate to the `5S_rRNA_Ecoli.seq` we generated from Spats located here: `/home/osboxes/Tutorials/secondary-structures/5S_rRNA_Ecoli`. Once you have selected `5S_rRNA_Ecoli.seq`, click "Open". 
   - Edit the "Output File" name from `5S_rRNA_Ecoli.ct` to `5S_rRNA_Ecoli_noSHAPE.ct` so we can compare these predictions with those with SHAPE-Seq data we will make later. 
   - Click "Start"
   - This will simultaneously generate MFE and MEA structures. Additionally this step will generate other files, in particular it will also generate a partition function in the file `5S_rRNA_Ecoli_noSHAPE.pfs`. Click on "MFE Structure" and "MEA Structure" to look at these predicted structures. 
     - The first structure are the MFE and MEA structure respectively. The next "best" structures will be labeled as structure 2 or greater. 
     - Click on "MFE Structure" again and then from the top tabs, click on "Draw" and then "Go to Structure...". This will popup a window that allows you to look at the next MFE structures. 
   - The next best MEA structures were not generated automatically with default values from the previous step, so let's rerun and explicitly go for multiple structures. 
     - Click on "RNA" and then "MaxExpect: Predict RNA MEA Structure" 
     - Click on the "..." in the "Partition Function Save File" line. Select `5S_rRNA_Ecoli_noSHAPE.pfs` file.
     - Type in "0" for "Window Size:". 
       - When this parameter is greater than 0, it screens out structures that have differing base pairs ± the window size away from each other and otherwise no other distinct base pairs. This makes the structures outputted more distinct from each other rather than very similar structures. By setting the window size to 0, we are turning this feature off. 
     - Change the "CT file:" name to "5S_rRNA_Ecoli_noSHAPE_multMEA.ct" and then click "Open"
     - You will now see multiple MEA structures that you can look through by clicking on "Draw" and then "Go to Structure...". 
5. Now we will statistically sample a structure
   - Click on "RNA" and then "Stochastic RNA Sampling" 
   - Click on the "..." in the "Partition Function Save File" line. Select `5S_rRNA_Ecoli_noSHAPE.pfs` file. 
   - Rename the "CT File" line to `/home/rnasim2016/Tutorials/secondary-structures/5S_rRNA_Ecoli/5S_rRNA_Ecoli_noSHAPE_sample.ct`.
   - We will leave the defaults for "Ensemble Size" and "Random Seed". Press "START"
     - Ensemble Size = number of structures to sample
     - Random Seed = generates different samples when you vary this number
   - A window will pop open with the 1000 structures you just sampled. You can browse these by clicking on "Draw" and then "Go to Structure...".

### RNAstructure with SHAPE-Seq reactivities
Now we will repeat the predictions, but with SHAPE constraints. 
1. If RNAstructure GUI is not already open: 
   - Click on the 'File Manager' icon in the bottom left-side of the screen. Go to Programs -> RNAstructure -> exe
   - Double click `RNAstructureScript` and then click `Execute`. This will start the RNAstructure GUI. 
2. Click on the "Structure Prediction" tab and then click on "Single Sequence"
3. We will use the window that just popped up to do MFE and MEA predictions
   - Make sure "RNA" is selected and then select "Load from File" 
   - Click on "..." for the Sequence File line. Click on the "Files of Type:" drop down and select "Sequence Files (*.seq)". Navigate to the `5S_rRNA_Ecoli.seq` we generated from Spats located here: `/home/osboxes/Tutorials/secondary-structures/5S_rRNA_Ecoli`. Once you have selected `5S_rRNA_Ecoli.seq`, click "Open". 
   - Edit the "Output File" name from `5S_rRNA_Ecoli.ct` to `5S_rRNA_Ecoli_SHAPE.ct` so we can compare these predictions with those without SHAPE-Seq data. 
   - Click the "Constraints" tab in the middle of the "Predict a Secondary Structure" window
     - Click on "..." next to "SHAPE File" line and then select `5S_rRNA_Ecoli.shape`
     - Change "SHAPE Intercept" to `-0.3`
     - Change "SHAPE Slope" to `1.1`
   - Click "Start"
   - This will simultaneously generate MFE and MEA structures. Additionally this step will generate other files, in particular it will also generate a partition function in the file `5S_rRNA_Ecoli_SHAPE.pfs`. Click on "MFE Structure" and "MEA Structure" to look at these predicted structures. You can also click on "MFE Structure + SHAPE" and "MEA Structure + SHAPE" to look at these predicted structures with SHAPE reactivities overlaid. 
     - The first structure are the MFE and MEA structure respectively. 
     - Click on "MFE Structure + SHAPE" again and then from the top tabs, click on "Draw" and then "Go to Structure...". This allows you to look at the next MFE structures. 
   - The next best MEA structures were not generated automatically with default values from the previous step, so let's rerun and explicitly go for multiple structures. 
     - Click on "RNA" and then "MaxExpect: Predict RNA MEA Structure" 
     - Click on the "..." in the "Partition Function Save File" line. Select `5S_rRNA_Ecoli_SHAPE.pfs` file.
     - Type in "0" for "Window Size:". 
       - When this parameter is greater than 0, it screens out structures that have base pairs ± the window size away from each other and no other distinct base pairs. This makes the structures outputted more distinct from each other rather than very similar structures. By setting the window size to 0, we are turning this feature off. 
     - Change the "CT file:" name to "5S_rRNA_Ecoli_SHAPE_multMEA.ct" and then click "START"
     - You will now see multiple MEA structures that you can look through by clicking on "Draw" and then "Go to Structure...". 
4. Now we will statistically sample a structure
   - Click on "RNA" and then "Stochastic RNA Sampling" 
   - Click on the "..." in the "Partition Function Save File" line. Select `5S_rRNA_Ecoli_SHAPE.pfs` file. 
   - Rename the "CT File" line to `/home/osboxes/Tutorials/secondary-structures/5S_rRNA_Ecoli/5S_rRNA_Ecoli_SHAPE_sample.ct` and click "Open".
   - We will leave the defaults for "Ensemble Size" and "Random Seed". Press "START"
     - Ensemble Size = number of structures to sample
     - Random Seed = generates different samples when you vary this number
   - A window will pop open with the 1000 structures you just sampled. You can browse these by clicking on "Draw" and then "Go to Structure...".


### Check accuracy of predicted structure with accepted structure
1. Click on the icon of a pencil near the top.
2. Open the file `/home/osboxes/Tutorials/secondary-structures/accepted_structures/5S_Ecoli_correct.ct`. This will draw the crystal structure of the _E. coli_ 5S rRNA. 
3. Take a look at differences and similarities of the structures you have predicted through these various methods and with and without SHAPE direction compared to the crystal structure. Do you think adding in SHAPE reactivities increased the predictive accuracy for each method? 


### Predicting secondary structures of more RNAs
If you have time, feel free to use other features of RNAstructure and trying StructureEditor, which has more features specifically for RNA structure drawing. 
Also there are two more SHAPE-Seq experiments and accepted structures you can try in the folders:
- `/home/rnasim2016/Tutorials/secondary-structures/SHAPE-Seq`
- `/home/rnasim2016/Tutorials/secondary-structures/accepted_structures`


### Acknowledgements
I would like to thank my kind lab mates for testing out this workshop and Prof. Dave Matthews for answering my questions about RNAstructure. Thank you all for your time and attention. I hope you have learned something useful to your research today!