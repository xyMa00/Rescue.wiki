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
[[Download]](https://github.com/xyMa00/Rescue/seurat_pbmc/4000/10000/data/pbmc3k_9_10000_celltypes.txt)
*pbmc3k_9_10000_celltypes.txt*\
[[Download]](https://github.com/xyMa00/Rescue/seurat_pbmc/4000/10000/data/pbmc3k_9_10000_counts.txt)
*pbmc3k_9_10000_counts.txt*

### Then run 

     python create_dataset.py --out_path seurat_pbmc/4000/10000 --data_path seurat_pbmc/4000/10000/data
You will generate a *.h5ad file.
It contains the expression value of each gene per sample and the percentage of each cell type per sample in its.obs.\
Get downloaded simulated Bulk RNA-seq data.[[Download]](https://github.com/xyMa00/Rescue/seurat_pbmc/4000/10000/train/pbmc3k_9_10000_4000.h5ad)
*pbmc3k_9_10000_4000.h5ad*

*You can also generate data for testing in the same way.*[[Download]](https://github.com/xyMa00/Rescue/seurat_pbmc/4000/10000/test/pbmc3k_9_10000_1000.h5ad)
### Run Rescue to train 
    python Rescue.py --dataPath seurat_pbmc/4000/10000/train/pbmc3k_9_10000_4000.h5ad --testPath seurat_pbmc/4000/10000/test/pbmc3k_9_10000_1000.h5ad

all results are saved in default output dir *output/*\
You will get a *.pt file.[[Download]](https://github.com/xyMa00/Rescue/seurat_pbmc/4000/10000/save_model/model_pbmc3k_9_10000_4000.pt)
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


