### Calculating reactivities from sequencing reads

SHAPE-Seq sequencing reads will be processed by [[Spats | https://github.com/LucksLab/spats]] to obtain reactivities. 

We will calculate reactivities of the _E. coli_ 5S rRNA in this workshop. 
1. Click on the 'PCManFM-Qt File Manager (File Manager)' icon in the bottom left-side of the screen, and the icon looks like a little blue cabinet. Go to Tutorials -> secondary-structures -> 5S_rRNA_Ecoli
   - Full path is `/home/rnasim2016/Tutorials/secondary-structures/5S_rRNA_Ecoli`
2. Create an empty configuration file: 
   - Click on the 'Tool' tab and then click on 'Open Terminal'
   - A terminal will open at the `5S_rRNA_Ecoli` folder
   - Type `spats_tool init` in the terminal and press `Enter`
   - You will notice in the 'File Manager' that a new file called 'spats.config' has been created
3. Edit the configuration file, 'spats.config':
   - Double-click on 'spats.config'. This will open up the file in a text editor.
   - Edit the lines so the following variables are defined as the following: 

     >cotrans=False  
     >target=./5S.fa  
     >r1=./data/17562-AD1AW-KEW1-5S-2p1-23FEB15-ATCACG_S1_L001_R1_001.fastq.gz  
     >r2=./data/17562-AD1AW-KEW1-5S-2p1-23FEB15-ATCACG_S1_L001_R2_001.fastq.gz  
      
     Be sure to remove the '#' at the beginning of the above four lines. 
     - cotrans is a variable to indicate whether or not we are looking at cotranscriptional SHAPE-Seq data
     - r1 and r2 indicates where our sequencing data is located. SHAPE-Seq uses paired-end sequencing so r1 indicates Read 1's file and r2 indicates Read 2's file.
     - targets is a FASTA file that contains the sequence we are aligning our reads to.
   - Save the file
3. Now that we have configured spats, let's run it!
   - In the terminal, type `spats_tool run` and press `Enter`. 
   - Spats will take about 30 seconds to run and you will see some output as it's running. 
   - When it is done, it will output some summary statistics in the terminal.
     - You have successfully processed ~800,000 sequencing reads in about 30 seconds!
   - Output files also have been created:
     1. run.spats - contains the processed data that we will next output into a more readable format
     2. spats.log - contains the run log
     3. spats.ipynb - This is still in development and we can ignore this file.
4. Output reactivities:
   - In the terminal, type `spats_tool dump run` and press `Enter`.
   - The output file '5S.csv' has now been generated.
5. Double click on '5S.csv' in the File Manager
   - You will notice 9 columns. For this workshop, we will use 3 of the columns: site, nt, and rho.
     - site = nucleotide number
     - nt = nucleotide sequence
     - rho = rho reactivity
6. Create reactivities and sequence files to be used in RNAstructure: 
   - Switch back to your terminal window and type `python parse_spats_output.py --input 5S.csv --linker "CTGACTCGGGCACCAAGGAC" --output_prefix 5S_rRNA_Ecoli` and then press `Enter`
     - input = Spats output that we are parsing
     - linker = Sequence that is ligated to the RNA in the SHAPE-Seq protocol for reverse transcription. Since this sequence is not part of the RNA of interest, we will remove this before making structure predictions. 
     - output_prefix = What to name output files
   - Two output files will be generated:
     1. 5S_rRNA_Ecoli.seq = sequence file
     2. 5S_rRNA_Ecoli.shape = reactivities file with rho reactivities
7. Now we're ready to make SHAPE-directed secondary structure prediction! Continue to [[Secondary structure prediction using RNAstructure | Secondary structure prediction]]. 