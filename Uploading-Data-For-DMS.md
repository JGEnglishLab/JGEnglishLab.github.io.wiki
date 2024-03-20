# Overview
For those who want to maintain and push data to the you will need to be a member of the JGEnglishLab github group. 
To push new data to the visualizer you will need to
1. Clone the repository locally.
2. Add new data as it is generated.
3. Commit and push the new data when you are ready for it to go live.

# Clone the repository
Start by cloning the JGEnglishLab.github.io repository. 

Do this by running `git clone https://github.com/JGEnglishLab/JGEnglishLab.github.io.git` in the directory where you want to keep all the data.

Then delete the `tre_mpra/` dirctory and the `mpra_vis.html` file. You will not need either of them.

You only need to clone the repository once. After you do you can come back and add new data whenever you want.

# Add new data
When you have new data that you are want to go live there are a few steps that you need to take.
1. Add the raw data
2. Download and add the gnomad file
3. Modify the `metaData.tsv` file
4. Modify the `descriptions.json` file
5. If you protein is a GPCR download the snakeplot svg

## Add raw data
All of the raw data should be kept in /dms/data/raw_data.

The raw data is assumed to look like this. `wrangle.R` takes this input format and converts it to data used by the visualizer


<img width="428" alt="Screen Shot 2024-03-20 at 3 12 32 PM" src="https://github.com/JGEnglishLab/JGEnglishLab.github.io/assets/64994860/546d71e7-8482-4bb0-8ad6-7ea690f73012">

The conditions are listed along the top row. The mutation names are listed along the first column. The key word "score" indicates the value for each mutation and each condition (columns with "SE" or "epsilon" are ignored). If the input files don't look like this, you will need to either, modify the input files to match this format, or change `wrangle.R` to accept your new input file format.


Another important not is that `wrangle.R` assumes all insertions to `G`, `GS`, or `GSG`. They are labeled as i1, i2, and i3 respectively. If you start using other insertions you will need to modify `wrangle.R`