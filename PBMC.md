## Tutorial on PBMC dataset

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
    library(patchwork)
    library(ggplot2)
    library(viridis)
    
### Load the PBMC dataset and initialize the Seurat object

    pbmc.data <- Read10X(data.dir = "/filtered_gene_bc_matrices/hg19/")
    pbmc <- CreateSeuratObject(counts = pbmc.data, project = "pbmc3k", min.cells = 3, min.features = 200)
    
###  Filter cells

    pbmc[["percent.mt"]] <- PercentageFeatureSet(pbmc, pattern = "^MT-")
    pbmc <- subset(pbmc, subset = nFeature_RNA > 200 & nFeature_RNA < 2500 & percent.mt < 5)

### Normalizing the data and select highly variable features

    pbmc <- NormalizeData(pbmc, normalization.method = "LogNormalize", scale.factor = 10000)
    pbmc <- FindVariableFeatures(pbmc, selection.method = "vst", nfeatures = 10000)
     
*select variable features:*

<img src="png/pbmc_variable_features_plot.png" width="400"/>

### Plot heatmap:

    pbmc.celltypemarkers <- FindAllMarkers(pbmc, only.pos = TRUE, min.pct = 0.4, logfc.threshold = 0.585)
    pbmc.celltypemarkers %>%
        group_by(cluster) %>%
        top_n(n = 8, wt = avg_log2FC) -> top8
    png(filename="Heatmap.png", width=1200, height=1000)
    DoHeatmap(subset(pbmc, downsample = 500), slot="data", features = top8$gene) + NoLegend() + scale_fill_viridis()
    dev.off()
    
*heatmap:*

<img src="png/pbmc_Heatmap.png" width="350"/>

### Scaling the data, perform linear dimensional reduction

    all.genes <- rownames(pbmc)
    pbmc <- ScaleData(pbmc, features = all.genes)
    pbmc <- RunPCA(pbmc, features = VariableFeatures(object = pbmc))

### Cluster the cells

    pbmc <- FindNeighbors(pbmc, dims = 1:10)
    pbmc <- FindClusters(pbmc, resolution = 0.5)
    pbmc <- RunUMAP(pbmc, dims = 1:10)
    
    DimPlot(object = pbmc, reduction = "umap", pt.size = 4, label = TRUE, label.size = 10) +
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

<img src="png/pbmc_umap.png" width="350"/>

### Cell type annotation

    # find all markers of cluster 2
    cluster2.markers <- FindMarkers(pbmc, ident.1 = 2)
    # find all markers distinguishing cluster 5 from clusters 0 and 3
    cluster5.markers <- FindMarkers(pbmc, ident.1 = 5, ident.2 = c(0, 3))
    seurat_clusters <- pbmc@meta.data$seurat_clusters
    pbmc.markers <- FindAllMarkers(pbmc, only.pos = TRUE)
    pbmc.markers %>%
    group_by(cluster) %>%
    dplyr::filter(avg_log2FC > 1)
    cluster0.markers <- FindMarkers(pbmc, ident.1 = 0, logfc.threshold = 0.25, test.use = "roc", only.pos = TRUE)
    new.cluster.ids <- c("Naive CD4 T", "CD14+ Mono", "Memory CD4 T", "B", "CD8 T", "FCGR3A+ Mono",
    "NK", "DC", "Platelet")
    names(new.cluster.ids) <- levels(pbmc)
    pbmc <- RenameIdents(pbmc, new.cluster.ids)
    
*cluster with annotation:*

<img src="png/pbmc3k_umap.jpg" width="350"/>

### Save cell type files and scRNA-seq expression matrices

    celltypes <- pbmc@active.ident
    write.table(celltypes, file = "pbmc3k_9_10000_celltypes.txt", sep = "\t", row.names = TRUE, col.names = TRUE, quote = FALSE)
    
    variable_features <- VariableFeatures(pbmc)
    # 获取表达矩阵
    expression_matrix <- GetAssayData(pbmc, slot = "counts")[variable_features, ]
    expression_matrix_t <- t(expression_matrix)
    write.table(expression_matrix_t,"pbmc3k_9_10000_counts.txt", sep = "\t", quote = FALSE, col.names = TRUE, row.names = TRUE)
    
    
Get downloaded scATAC-seq data.[[Download]](http://zhanglab.net/SCALE_SOURCE_DATA/LUSC.tar)
 *pbmc3k_9_10000_counts.txt and pbmc3k_9_10000_celltypes.txt*
 
## Simulation of bulk RNA-seq samples from scRNA-seq data
You need two files about scRNA-seq data: *_celltypes.txt and _counts.txt.

### Then run 

    simulate.py
You will generate a *.h5ad file.
It contains the expression value of each gene per sample and the percentage of each cell type per sample in its.obs.\
Get downloaded simulated Bulk RNA-seq data.[[Download]](http://zhanglab.net/SCALE_SOURCE_DATA/LUSC.tar)
*pbmc3k_9_10000_4000.h5ad*

*You can also generate data for testing in the same way.*[[Download]](http://zhanglab.net/SCALE_SOURCE_DATA/LUSC.tar)
### Run Rescue to train 
    Rescue.py -d pbmc3k_9_10000_4000.h5ad -t pbmc3k_9_10000_1000.h5ad -k 9

all results are saved in default output dir *output/*\
You will get a *.pt file.[[Download]](http://zhanglab.net/SCALE_SOURCE_DATA/LUSC.tar)
*model_pbmc3k_9_10000_4000.pt*

## Finally, you can use a trained model to make predictions.
### Run 

    Rescue.py -d pbmc3k_9_10000_4000.h5ad -t pbmc3k_9_10000_1000.h5ad -k 9 '--pretrain True

### Evaluate the results 
RMSE:

<img src="png/pbmc_rmse_boxplots.png" width="400"/>

CCC:

<img src="png/pbmc_scatter_plot_all.png" width="350"/>


