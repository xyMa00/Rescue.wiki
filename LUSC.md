## Tutorial on LUSC dataset

## Installation

### Tnstall from GitHub

	git clone git@github.com:xyMa00/Rescue.git
	cd Rescue
	python setup.py install
	
## scRNA-seq preprocessing
Here we use R program to preprocess scRNA-seq data.

### First load the required R package 

    library(dplyr)
    library(Seurat)
    library(Signac)
    library(Matrix)
    library(ggplot2)
    library(viridis)
    
### Remove duplicate genes and genes that express all zeros

    duplicated_rows <- duplicated(data[, 1])
    if (any(duplicated_rows)) {
      print("Found duplicated row names.")
      data <- data[!duplicated_rows, ]
      rownames(data) <- data[, 1]
      data <- data[, -1]
    }
    non_zero_rows <- rowSums(data[, -1] != 0) > 0
    data <- data[non_zero_rows, ]

### Normalizing the data and select highly variable features

    lusc <- CreateSeuratObject(data,project = 'LUSC_IA3_BC3_10')
    lusc <- NormalizeData(lusc)
    lusc <- FindVariableFeatures(lusc, selection.method = "vst", nfeatures =2500)
     
*select variable features:*

<img src="png/variable_features.png" width="400"/>

### Plot heatmap:

    data.celltypemarkers <- FindAllMarkers(data, only.pos = TRUE, min.pct = 0.4, logfc.threshold = 0.585)
    data.celltypemarkers %>%
        group_by(cluster) %>%
        top_n(n = 8, wt = avg_log2FC) -> top8
    png(filename="Heatmap.png", width=1200, height=1000)
    DoHeatmap(subset(data, downsample = 500), slot="data", features = top8$gene) + NoLegend() + scale_fill_viridis()
    dev.off()
    
*heatmap:*

<img src="png/LUSC_IA3_BC3_10.png" width="350"/>

### Scaling the data, perform linear dimensional reduction

    all.genes <- rownames(lusc)
    lusc <- ScaleData(lusc, features = all.genes)
    lusc <- RunPCA(lusc, features = VariableFeatures(object = lusc))

### Cluster the cells

    lusc_fn <- FindNeighbors(lusc, dims = 1:10)
    lusc <- FindClusters(lusc_fn, resolution = 0.1)
    lusc <- RunUMAP(lusc, dims = 1:10)
    
    png("umap.png", width = 800, height = 800)
    DimPlot(object = lusc, reduction = "umap", pt.size = 4, label = TRUE, label.size = 10) +
      NoLegend() +
      theme(
        axis.title = element_text(size = 30, face = "bold"),
        axis.text = element_text(size = 30, face = "bold"),
        legend.title = element_text(size = 16),
        legend.text = element_text(size = 16),
        plot.title = element_text(size = 18, face = "bold")
      )
    dev.off()
    
*cluster:*

<img src="png/LUSC_IA3_BC3_10_umap.png" width="350"/>

### Cell type annotation

    seurat_clusters <- lusc@meta.data$seurat_clusters
    Celltype <- paste0("C", seurat_clusters)
    lusc@meta.data$Celltype <- Celltype

### Save cell type files and scRNA-seq expression matrices

    meta_data <- lusc@meta.data
    write.table(meta_data, file = "LUSC_IA3_BC3_10_2500_celltypes.txt", sep = "\t", row.names = TRUE, col.names = TRUE, quote = FALSE)
    
    counts_matrix <- GetAssayData(lusc, slot = "counts")
    counts_matrix_t <- t(counts_matrix)
    write.table(counts_matrix_t, file = "LUSC_IA3_BC3_10_2500_counts.txt", sep = "\t", row.names = TRUE, col.names = TRUE, quote = FALSE)
    
Get downloaded scATAC-seq data.[[Download]](http://zhanglab.net/SCALE_SOURCE_DATA/LUSC.tar)
 *LUSC_IA3_BC3_10_2500_counts.txt and LUSC_IA3_BC3_10_2500_celltypes.txt*
 
## Simulation of bulk RNA-seq samples from scRNA-seq data
You need two files about scRNA-seq data: *_celltypes.txt and _counts.txt.

### Then run 

    simulate.py
You will generate a *.h5ad file.
It contains the expression value of each gene per sample and the percentage of each cell type per sample in its.obs.\
Get downloaded simulated Bulk RNA-seq data.[[Download]](http://zhanglab.net/SCALE_SOURCE_DATA/LUSC.tar)
*LUSC_IA3_BC3_10_2500_5000_4000.h5ad*

*You can also generate data for testing in the same way.*[[Download]](http://zhanglab.net/SCALE_SOURCE_DATA/LUSC.tar)
### Run Rescue to train 
    Rescue.py -d LUSC_IA3_BC3_10_2500_5000_4000.h5ad -t LUSC_IA3_BC3_10_2500_2000.h5ad -k 10

all results are saved in default output dir *output/*\
You will get a *.pt file.[[Download]](http://zhanglab.net/SCALE_SOURCE_DATA/LUSC.tar)
*model_LUSC_IA3_BC3_10_2500_5000_4000.pt*

## Finally, you can use a trained model to make predictions.
### Run 

    Rescue.py -d LUSC_IA3_BC3_10_2500_5000_4000.h5ad -t LUSC_IA3_BC3_10_2500_2000.h5ad -k 10 '--pretrain True

### Evaluate the results 
RMSE:

<img src="png/rmse_violinplots.png" width="400"/>

CCC:

<img src="png/scatter_plot_ccc.png" width="350"/>


