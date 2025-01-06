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
[[Download]](https://drive.google.com/drive/folders/12jULcggdCdQ_QZFmW08hC3UjBXVVlQyX?usp=drive_link)
*others_2500_8_celltypes.txt*\
[[Download]](https://drive.google.com/drive/folders/12jULcggdCdQ_QZFmW08hC3UjBXVVlQyX?usp=drive_link)
*others_2500_8_counts.txt*\
(single-cell data containing 196 additional samples)

#### Then run 

     python create_dataset.py --out_path Intestine/train/others --data_path Intestine/train/others/data
You will generate a *.h5ad file.
It contains the expression value of each gene per sample and the percentage of each cell type per sample in its.obs.\
Get downloaded simulated Bulk RNA-seq data.\
[[Download]](https://drive.google.com/drive/folders/11ifkN_00_iNgQa4K3mMuyqiGQ3YprgLu?usp=drive_link)
*others_2500_8_4000.h5ad*

*You can also generate data for testing in the same way.*[[Download]](https://drive.google.com/drive/folders/1amfwC8xajDPfQTUpnBcYBIYZB9QV7vtD?usp=drive_link)
#### Run Rescue to train 
    python Rescue.py --dataPath Intestine/train/others/others_2500_8_4000.h5ad --testPath Intestine/test/exp7-human-200/exp7-human-200_2500_8_1000.h5ad

all results are saved in default output dir *output/*\
You will get a *.pt file.\
[[Download]](https://drive.google.com/drive/folders/1iS1cxZkHPdT869l25tWd0uOq3RqCDC7G?usp=drive_link)
*Intestine_others_2500_8_4000.pt*

### Finally, you can use a trained model to make predictions.
#### Run 

    python Rescue.py --dataPath Intestine/train/others/others_2500_8_4000.h5ad --testPath Intestine/test/exp7-human-200/exp7-human-200_2500_8_1000.h5ad --modelPath pre/Intestine_others_2500_8_4000.pt --pretrain

#### Evaluate the results 
RMSE:

    file = 'BBI/Intestine/marge/pred'
    file0_path = file + '/truth_data.txt'
    file1_path = file + '/out_predict_scaden.txt'
    file2_path = file + '/prediction_CSx.txt'
    # file3_path = file + '/prediction_cmp.txt'
    file4_path = file + '/prediction_music.txt'
    file5_path = file + '/prediction_nnls.txt'
    file6_path = file + '/prediction_res_4000.txt'
    # file7_path = file + '/prediction_DWLS.txt'
    file8_path = file + '/prediction_BayesPrism.txt'
    lie = 9
   
    file_paths = [file6_path, file1_path, file2_path, file4_path, file5_path, file8_path]
    all_rmse_values = []
    data1 = get_data(file0_path, lie)
    for file_path in file_paths:
        # data1 = get_data(file0_path)
        data2 = get_data(file_path, lie)
        rmse_values = []
        for row1, row2 in zip(data1, data2):
            rmse_values.append(np.sqrt(mean_squared_error(row1, row2)))
        all_rmse_values.append(rmse_values)
    plt.figure(figsize=(8, 4))
    colors = ['#E64B35', '#4DBBD5', '#3C5488', '#F39B7F', '#E6A5D7', '#F5D86A']
    boxprops = [dict(facecolor=color) for color in colors]
    for patch, color in zip(plt.boxplot(all_rmse_values, patch_artist=True, flierprops=dict(marker='o', markersize=8))['boxes'], colors):
        patch.set_facecolor(color)
    file_name = ['Rescue', 'Scaden', 'CSx', 'MuSiC', 'NNLS', 'BayesPrism']
    plt.xticks(ticks=range(1, len(file_paths) + 1), labels=file_name, fontsize=15)
    plt.yticks(fontsize=15)
    plt.ylabel('RMSE', fontsize=15)
    plt.grid(False)


    plt.savefig(file+'/plot_results/rmse_boxplot_all.png', dpi=600)
    plt.show()

<img src="png/rmse_boxplot_all_6_intestine.png" width="400"/>

CCC:

    file = 'BBI/Intestine/marge/pred'
    file0_path = file + '/truth_data.txt'
    file1_path = file + '/out_predict_scaden.txt'
    file2_path = file + '/prediction_CSx.txt'
    file3_path = file + '/prediction_music.txt'
    file4_path = file + '/prediction_nnls.txt'
    file5_path = file + '/prediction_res_4000.txt'
    file6_path = file + '/prediction_BayesPrism.txt'
    lie = 9
    
    file_paths = [file5_path, file1_path, file2_path, file3_path, file4_path, file6_path]
    all_ccc_values = []
    data1 = get_data(file0_path, lie)
    for file_path in file_paths:
        data2 = get_data(file_path, lie)
        ccc_values = []
        for row1, row2 in zip(data1, data2):
            ccc_values.append(lins_ccc(row1, row2))
        all_ccc_values.append(ccc_values)
    plt.figure(figsize=(8, 4))
    colors = ['#E64B35', '#4DBBD5', '#3C5488', '#F39B7F', '#E6A5D7', '#F5D86A']

    boxplot = plt.boxplot(all_ccc_values, patch_artist=True, flierprops=dict(marker='o', markersize=8))
    for patch, color in zip(boxplot['boxes'], colors):
        patch.set_facecolor(color)
    file_name = ['Rescue', 'Scaden', 'CSx', 'MuSiC', 'NNLS', 'BayesPrism']
    plt.xticks(ticks=range(1, len(file_paths) + 1), labels=file_name, fontsize=15)
    plt.yticks(fontsize=15)
    plt.ylabel('CCC', fontsize=15)
    plt.grid(False)

    plt.savefig(file+'/plot_results/ccc_boxplot_all.png', dpi=600)
    plt.show()

<img src="png/ccc_boxplot_all_6_intestine.png" width="400"/>

Scatter plot:


    file = 'BBI/Intestine/marge/pred'
    file1_path = file + '/truth_data.txt'
    file2_path = file + '/prediction_res_4000.txt'
    
    df1 = pd.read_csv(file1_path, sep='\t')
    df2 = pd.read_csv(file2_path, sep='\t')
    columns_to_use = df1.columns[1:9]
    data1 = df1[columns_to_use]
    data2 = df2[columns_to_use]
    long_vector1 = data1.to_numpy().flatten()
    long_vector2 = data2.to_numpy().flatten()
    plt.figure(figsize=(5, 5))
    plt.scatter(long_vector1, long_vector2, alpha=0.5, s=200, color='#E64B35')
    # plt.scatter(long_vector1, long_vector2, alpha=0.5, s=200, color='#4DBBD5')
    # plt.scatter(long_vector1, long_vector2, alpha=0.5, s=200, color='#00A087')
    # plt.scatter(long_vector1, long_vector2, alpha=0.5, s=200, color='#3C5488')
    # plt.scatter(long_vector1, long_vector2, alpha=0.5, s=200, color='#F39B7F')
    # plt.scatter(long_vector1, long_vector2, alpha=0.5, s=200, color='#E6A5D7')

    plt.plot([0, 1], [0, 1], color=(126/255, 126/255, 126/255), linestyle='--', linewidth=3)
    plt.title(f"{filename}", fontsize=20)
    plt.xlabel('Truth', fontsize=20)
    plt.ylabel('Prediction', fontsize=20)
    plt.xticks(fontsize=19)
    plt.yticks(fontsize=19)
    plt.tight_layout()
    plt.grid(False)
    plt.savefig(file + '/plot_results/' + filename + '_scatter_plot_' + bulkname + '.png', dpi=600)
    plt.show()

<img src="png/scatter_plot_all_6_intestine.png" width="500"/>

heatmap:

    file = 'BBI/Intestine/marge/pred'
    file0_path = file + '/truth_data.txt'
    file1_path = file + '/out_predict_scaden.txt'
    file2_path = file + '/prediction_CSx.txt'
    file3_path = file + '/prediction_music.txt'
    file4_path = file + '/prediction_nnls.txt'
    file5_path = file + '/prediction_res_4000.txt'
    file6_path = file + '/prediction_BayesPrism.txt'
    
    file_paths = [file0_path, file5_path, file1_path, file2_path, file3_path, file4_path, file6_path]
    file_name = ['Real', 'Rescue', 'Scaden', 'CSx', 'MuSiC', 'NNLS', 'BayesPrism']
    num_files = len(file_paths)
    ncols = 7

    nrows = (num_files + 1) // ncols

    fig, axes = plt.subplots(nrows=nrows, ncols=ncols, figsize=(21, nrows * 9))
    plt.subplots_adjust(wspace=0.2, hspace=0.2)

    for i, file_path in enumerate(file_paths):
        data = pd.read_csv(file_path, sep='\t', index_col=0)
        row = i // ncols
        col = i % ncols
        ax = axes[row, col] if nrows > 1 else axes[col]

        filename = file_name[i]

        show_cbar = (i == num_files - 1)
        sns.heatmap(data, cmap='coolwarm', annot=False, vmin=0, vmax=0.48, ax=ax, cbar=show_cbar)
        ax.set_title(filename, fontsize=18)
        if i == 0:
            ax.set_ylabel('Sample', fontsize=16)
        else:
            ax.set_ylabel('')
            ax.set_yticklabels([])
        ax.tick_params(axis='x', labelsize=12)
        ax.tick_params(axis='y', labelsize=14)
    plt.tight_layout()
    
    plt.savefig(file + '/plot_results/combined_heatmaps_5_1.png', dpi=600)
    plt.show()


<img src="png/combined_heatmaps_6_intestine.png" width="500"/>
