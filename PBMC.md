## Tutorial on PBMC(3k) dataset

## Installation

### Install from GitHub

	git clone git@github.com:xyMa00/Rescue.git
	cd Rescue
	python setup.py install
	
## scRNA-seq preprocessing
You can use Python, R, or other programming languages for data preprocessing to get cell type files and scRNA-seq expression matrices.\
Here, we take R as an example.**[Tutorial PBMC(3k)_R](https://github.com/xyMa00/Rescue/wiki/PBMC_R)**

## Simulation of bulk RNA-seq samples from scRNA-seq data
You need two files about scRNA-seq data: *_celltypes.txt and _counts.txt.\
[[Download]](https://drive.google.com/drive/folders/1yNgca6HLL0jyo98l4K6m1DVWl8VW0ZAQ?usp=drive_link)
*pbmc3k_9_10000_celltypes.txt*\
[[Download]](https://drive.google.com/drive/folders/1yNgca6HLL0jyo98l4K6m1DVWl8VW0ZAQ?usp=drive_link)
*pbmc3k_9_10000_counts.txt*

### Then run 

     python create_dataset.py --out_path seurat_pbmc/4000/10000 --data_path seurat_pbmc/4000/10000/data
You will generate a *.h5ad file.
It contains the expression value of each gene per sample and the percentage of each cell type per sample in its.obs.\
Get downloaded simulated Bulk RNA-seq data.\
[[Download]](https://drive.google.com/drive/folders/1UEuPThxRZd6F3G0flpZeyFs6qHZqjxRv?usp=drive_link)
*pbmc3k_9_10000_4000.h5ad*

*You can also generate data for testing in the same way.*[[Download]](https://drive.google.com/drive/folders/164fI4fI0x_JAekASi93Ekp8FwZmVZm3s?usp=drive_link)
### Run Rescue to train 
    python Rescue.py --dataPath seurat_pbmc/4000/10000/train/pbmc3k_9_10000_4000.h5ad --testPath seurat_pbmc/4000/10000/test/pbmc3k_9_10000_1000.h5ad

all results are saved in default output dir *output/*\
You will get a *.pt file.\
[[Download]](https://drive.google.com/drive/folders/1cwGAovEvXQ6vcCnhu14QuN-oT1BaBO2I?usp=drive_link)
*model_pbmc3k_9_10000_4000.pt*

## Finally, you can use a trained model to make predictions.
### Run 

    python Rescue.py --dataPath seurat_pbmc/4000/10000/train/pbmc3k_9_10000_4000.h5ad --testPath seurat_pbmc/4000/10000/test/pbmc3k_9_10000_1000.h5ad --modelPath pre/model_pbmc3k_9_10000_4000.pt --pretrain

### Evaluate the results 
RMSE:

<img src="png/pbmc_rmse_boxplots.png" width="450"/>

Scatter plot:

<img src="png/scatter_plots_pbmc.png" width="450"/>

CCC:

<img src="png/pbmc_scatter_plot_all.png" width="280"/>


