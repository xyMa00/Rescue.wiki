## Tutorial on Mouse dataset

## Installation

### Install from GitHub

	git clone git@github.com:xyMa00/Rescue.git
	cd Rescue
	python setup.py install

#### Load the raw data of the intestinal dataset
The raw data can be found here.[[Download]](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE107585)
 
 ### scRNA-seq preprocessing
You can use Python, R, or other programming languages for data preprocessing to get cell type files and scRNA-seq expression matrices.\
Here, you can process the data just like **[Tutorial PBMC_R](https://github.com/xyMa00/Rescue/wiki/PBMC_R)** to get cell type files 
and scRNA-seq expression matrices.

## Simulation of bulk RNA-seq samples from scRNA-seq data
You need two files about scRNA-seq data: *_celltypes.txt and _counts.txt.\
[[Download]](https://github.com/xyMa00/Mouse/seurat_pbmc/4000/data/Mouse_celltypes.txt)
*Mouse_celltypes.txt*\
[[Download]](https://github.com/xyMa00/Mouse/seurat_pbmc/4000/data/Mouse_counts.txt)
*Mouse_counts.txt*


### Then run 

     python create_dataset.py --out_path mouse/4000 --data_path mouse/4000/data
You will generate a *.h5ad file.
It contains the expression value of each gene per sample and the percentage of each cell type per sample in its.obs.\
Get downloaded simulated Bulk RNA-seq data.[[Download]](https://github.com/xyMa00/Rescue/mouse/4000/train/adata_mouse_train_16129_5000_4000.h5ad)
*adata_mouse_train_16129_5000_4000.h5ad*

*You can also generate data for testing in the same way.*[[Download]](https://github.com/xyMa00/Rescue/mouse/4000/test/adata_mouse_test_16129_5000_1000_16129.h5ad)
### Run Rescue to train 
    python Rescue.py --dataPath mouse/4000/train/adata_mouse_train_16129_5000_4000.h5ad --testPath mouse/4000/test/adata_mouse_test_16129_5000_1000_16129.h5ad

all results are saved in default output dir *output/*\
You will get a *.pt file.[[Download]](https://github.com/xyMa00/Rescue/mouse/4000/save_model/model_adata_mouse_train_16129_5000_4000.pt)
*model_adata_mouse_train_16129_5000_4000.pt*

## Finally, you can use a trained model to make predictions.
### Run 

    python Rescue.py --dataPath mouse/4000/train/adata_mouse_train_16129_5000_4000.h5ad --testPath mouse/4000/test/adata_mouse_test_16129_5000_1000_16129.h5ad --modelPath pre/model_adata_mouse_train_16129_5000_4000.pt --pretrain

### Evaluate the results 
RMSE:

<img src="png/rmse_violinplots_mouse.png" width="450"/>

CCC:

<img src="png/mouse_scatter_plot_all_mouse.png" width="280"/>


