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

    file = 'seurat_pbmc/4000/pred'
    file1_path = file + '/truth_data.txt'
    file2_path = file + '/prediction_res_4000.txt'
    
    df1 = pd.read_csv(file1_path, sep='\t')
    df2 = pd.read_csv(file2_path, sep='\t')
    columns_to_use = df1.columns[1:10]
    data1 = df1[columns_to_use]
    data2 = df2[columns_to_use]
    
    rmse_combined = pd.DataFrame()
    for col in columns_to_use:
        x = data1[col].values
        y = data2[col].values
        rmses = np.sqrt((x - y) ** 2)
        temp_df = pd.DataFrame({
            'RMSE': rmses,
            'Category': col
        })
        rmse_combined = pd.concat([rmse_combined, temp_df], axis=0)
    plt.figure(figsize=(24, 8))
    sns.boxplot(x='Category', y='RMSE', data=rmse_combined, palette='Set3', fliersize=13)
    plt.xlabel('Category', fontsize=25)
    plt.ylabel('RMSE', fontsize=25)
    plt.title('Boxplots of RMSE for Each Category', fontsize=25)
    plt.xticks(fontsize=22)
    plt.yticks(fontsize=22)
    plt.tight_layout()

    plt.savefig(file+'/plot_results/rmse_boxplots.png')
    #plt.show()


<img src="png/pbmc_rmse_boxplots.png" width="450"/>

Scatter plot:

    file = 'seurat_pbmc/4000/pred'
    file1_path = file + '/truth_data.txt'
    file2_path = file + '/prediction_res_4000.txt'
    
    df1 = pd.read_csv(file1_path, sep='\t')
    df2 = pd.read_csv(file2_path, sep='\t')
    columns_to_use = df1.columns[1:10]
    data1 = df1[columns_to_use]
    data2 = df2[columns_to_use]
    
    colors = ['orange', 'cyan', 'red', 'purple', 'HotPink', 'MediumOrchid', 'blue', 'green', 'Tomato']
    sim_val=[]
    for i, col in enumerate(columns_to_use):
        x = data1[col].values
        y = data2[col].values
        ax = axes[i // 3, i % 3]
        ax.scatter(x, y, color=colors[i % len(colors)], alpha=0.5)
        ax.set_title(f"{col}\n", fontsize=25)
        ax.set_xlabel('Truth\nRescue', fontsize=24)
        ax.set_ylabel('Prediction', fontsize=24)
        ax.tick_params(axis='both', which='major', labelsize=24)
    plt.tight_layout()

    plt.savefig(file+'/plot_results/scatter_plots.png', dpi=600)
    #plt.show()


<img src="png/scatter_plots_pbmc.png" width="450"/>

CCC:

    file = 'seurat_pbmc/4000/pred'
    file1_path = file + '/truth_data.txt'
    file2_path = file + '/prediction_res_4000.txt'
    
    df1 = pd.read_csv(file1_path, sep='\t')
    df2 = pd.read_csv(file2_path, sep='\t')
    columns_to_use = df1.columns[1:10]
    data1 = df1[columns_to_use]
    data2 = df2[columns_to_use]
    
    long_vector1 = data1.to_numpy().flatten()
    long_vector2 = data2.to_numpy().flatten()

    overall_ccc = lins_ccc(long_vector1, long_vector2)
    rmse_value_all = np.sqrt(mean_squared_error(long_vector1, long_vector2))
    print(f"Overall rmse: {rmse_value_all}")
    
    plt.figure(figsize=(5, 5))
    plt.scatter(long_vector1, long_vector2, alpha=0.5, s=100, color='HotPink')
    plt.title(f"{filename}\nScatter Plot with Lin's CCC: {overall_ccc:.2f}")
    plt.xlabel('Truth')
    plt.ylabel('Prediction')
    plt.grid(False)

    # plt.savefig(file+'/plot_results/scatter_plot_all.png')
    plt.show()

<img src="png/pbmc_scatter_plot_all.png" width="280"/>


