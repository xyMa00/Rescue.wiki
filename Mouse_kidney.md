## Tutorial on Mouse_kidney dataset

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
[[Download]](https://drive.google.com/drive/folders/1taEXivAiKSa6ddCj38HPLfTI0UDsh8ro?usp=drive_link)
*Mouse_kidney_celltypes.txt*\
[[Download]](https://drive.google.com/drive/folders/1taEXivAiKSa6ddCj38HPLfTI0UDsh8ro?usp=drive_link)
*Mouse_kidney_counts.txt*


### Then run 

     python create_dataset.py --out_path mouse_kidney/4000 --data_path mouse_kidney/4000/data
You will generate a *.h5ad file.
It contains the expression value of each gene per sample and the percentage of each cell type per sample in its.obs.\
Get downloaded simulated Bulk RNA-seq data.\
[[Download]](https://drive.google.com/drive/folders/1taEXivAiKSa6ddCj38HPLfTI0UDsh8ro?usp=drive_link)
*adata_mouse_kidney_train_16129_5000_4000.h5ad*

*You can also generate data for testing in the same way.*[[Download]](https://drive.google.com/drive/folders/1MbGftybTDcuN2DCDsuI9CabTB1wYfD8M?usp=drive_link)
### Run Rescue to train 
    python Rescue.py --dataPath mouse_kidney/4000/train/adata_mouse_kidney_train_16129_5000_4000.h5ad --testPath mouse_kidney/4000/test/adata_mouse_kidney_test_16129_5000_1000_16129.h5ad

all results are saved in default output dir *output/*\
You will get a *.pt file.\
[[Download]](https://drive.google.com/drive/folders/1ekh8spySqMzLg_SGH1jT6m6Nm7S1jqz8?usp=drive_link)
*model_adata_mouse_kidney_train_16129_5000_4000.pt*

## Finally, you can use a trained model to make predictions.
### Run 

    python Rescue.py --dataPath mouse_kidney/4000/train/adata_mouse_kidney_train_16129_5000_4000.h5ad --testPath mouse_kidney/4000/test/adata_mouse_kidney_test_16129_5000_1000_16129.h5ad --modelPath pre/model_adata_mouse_kidney_train_16129_5000_4000.pt --pretrain

### Evaluate the results 
RMSE:

    file = 'mouse_kidney/4000/pred'
    file1_path = file + '/truth_data.txt'
    file2_path = file + '/prediction_res_4000.txt'
    
    df1 = pd.read_csv(file1_path, sep='\t')
    df2 = pd.read_csv(file2_path, sep='\t')
    columns_to_use = df1.columns[1:14]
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
    plt.figure(figsize=(13, 5))
    sns.violinplot(x='Category', y='RMSE', data=rmse_combined, palette='Set3')
    plt.xlabel('Category', fontsize=20)
    plt.ylabel('RMSE', fontsize=20)
    plt.title('RMSE for Each Category', fontsize=25)
    plt.xticks(rotation=30, fontsize=20)
    plt.yticks(fontsize=20)
    plt.tight_layout()

    plt.savefig(file+'/plot_results/rmse_violinplots.png')
    plt.show()


<img src="png/rmse_violinplots_mouse_kidney.png" width="450"/>

CCC:

    file = 'mouse_kidney/4000/pred'
    file1_path = file + '/truth_data.txt'
    file2_path = file + '/prediction_res_4000.txt'
    
    df1 = pd.read_csv(file1_path, sep='\t')
    df2 = pd.read_csv(file2_path, sep='\t')
    columns_to_use = df1.columns[1:14]
    data1 = df1[columns_to_use]
    data2 = df2[columns_to_use]
    long_vector1 = data1.to_numpy().flatten()
    long_vector2 = data2.to_numpy().flatten()
    overall_ccc = lins_ccc(long_vector1, long_vector2)
    rmse_value_all = np.sqrt(mean_squared_error(long_vector1, long_vector2))
    print(f"Overall rmse: {rmse_value_all}")
    plt.figure(figsize=(5, 5))
    plt.scatter(long_vector1, long_vector2, alpha=0.5, s=100, color='Tomato')
    plt.title(f"{filename}\nScatter Plot with Lin's CCC: {overall_ccc:.2f}")
    plt.xlabel('Truth')
    plt.ylabel('Prediction')
    plt.grid(False)

    plt.savefig(file+'/plot_results/scatter_plot_all.png')
    plt.show()


<img src="png/mouse_kidney_scatter_plot_all.png" width="280"/>


