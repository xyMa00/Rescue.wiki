## Tutorial on Intestine dataset

## Installation

### Install from GitHub

	git clone git@github.com:xyMa00/Rescue.git
	cd Rescue
	python setup.py install

#### Load the raw data of the intestinal dataset
The raw data can be found here.[[Download]](https://atlas.fredhutch.org/data/bbi/descartes/human_gtex/downloads/data_summarize_fetus_data/Intestine_gene_count.RDS)
	
### scRNA-seq preprocessing
You can use Python, R, or other programming languages for raw data preprocessing to get cell type files and scRNA-seq expression matrices.\
Here, you can process the data just like **[Tutorial PBMC_R](https://github.com/xyMa00/Rescue/wiki/PBMC_R)** to get cell type files 
and scRNA-seq expression matrices.

### Simulation of bulk RNA-seq samples from scRNA-seq data
You need two files about scRNA-seq data: *_celltypes.txt and _counts.txt.\
[[Download]](https://github.com/xyMa00/Rescue/Intestine/train/others/data/others_2500_8_celltypes.txt)
*others_2500_8_celltypes.txt*\
[[Download]](https://github.com/xyMa00/Rescue/Intestine/train/others/data/others_2500_8_counts.txt)
*others_2500_8_counts.txt*\
(single-cell data containing 196 additional samples)

#### Then run 

     python create_dataset.py --out_path Intestine/train/others --data_path Intestine/train/others/data
You will generate a *.h5ad file.
It contains the expression value of each gene per sample and the percentage of each cell type per sample in its.obs.\
Get downloaded simulated Bulk RNA-seq data.[[Download]](https://github.com/xyMa00/Rescue/Intestine/train/others/others_2500_8_4000.h5ad)
*others_2500_8_4000.h5ad*

*You can also generate data for testing in the same way.*[[Download]](https://github.com/xyMa00/Rescue/Intestine/test/exp7-human-200/exp7-human-200_2500_8_1000.h5ad)
#### Run Rescue to train 
    python Rescue.py --dataPath Intestine/train/others/others_2500_8_4000.h5ad --testPath Intestine/test/exp7-human-200/exp7-human-200_2500_8_1000.h5ad

all results are saved in default output dir *output/*\
You will get a *.pt file.[[Download]](https://github.com/xyMa00/Rescue/Intestine/save_model/Intestine_others_2500_8_4000.pt)
*Intestine_others_2500_8_4000.pt*

### Finally, you can use a trained model to make predictions.
#### Run 

    python Rescue.py --dataPath Intestine/train/others/others_2500_8_4000.h5ad --testPath Intestine/test/exp7-human-200/exp7-human-200_2500_8_1000.h5ad --modelPath pre/Intestine_others_2500_8_4000.pt --pretrain

#### Evaluate the results 
RMSE:

<img src="png/rmse_boxplot_all_6_intestine.png" width="400"/>

CCC:

<img src="png/ccc_boxplot_all_6_intestine.png" width="400"/>

Scatter plot:

<img src="png/scatter_plot_all_6_intestine.png" width="500"/>

heatmap:

<img src="png/combined_heatmaps_6_intestine.png" width="500"/>
