
#  Google Search Data Analysis 

A complete data analysis project performed in **Google Colab** using an **Excel (.xls/.xlsx) dataset**.
This project includes data uploading, cleaning, preprocessing, encoding, visualization, and exporting the final cleaned dataset.

## 🚀 Project Overview

This project demonstrates a full data-analysis workflow on a Google Search dataset using **Python in Google Colab**.
It includes:

* Uploading Excel data
* Exploring dataset structure
* Cleaning missing & inconsistent values
* Handling categorical and numerical features
* Extracting features from date columns
* Encoding data
* Scaling numeric features
* Splitting into train/test sets
* Visualizing trends (bar, pie, line, scatter)
* Exporting cleaned data back to Excel

This project is designed for **beginners**, **students**, and **data-analysis learners**.

## 📁 Files Included

| File         
| `notebook.ipynb`           
| `data-export.xls/xlsx`                                    |


## 🛠️ Technologies Used

* **Python**
* **Google Colab**
* **Pandas**
* **NumPy**
* **Matplotlib**
* **Scikit-Learn**



### Step 1: Open Google Colab
File → Upload Notebook  



### Step 2: Upload Your Excel File

The first code cell will prompt you to upload:
python
from google.colab import files
uploaded = files.upload()
Upload your `.xls` or `.xlsx`

### Step 3: Run All Cells
Runtime → Run all
This will perform all:

* Cleaning
* Transformations
* Encoding
* Visualizations
* Train-test split
* Export

##  Visualizations Included

The notebook generates multiple plots:

* Bar Plot
* Pie Chart


## 🧹 Data Cleaning Steps

✔ Remove extra spaces
✔ Fix inconsistent data types
✔ Fill missing numeric values with **median**
✔ Fill missing categorical values with **mode**
✔ Detect & extract **year, month, day** from date columns
✔ Convert categorical data using Label Encoding
✔ Scale numeric values using StandardScaler


## 🤖 Machine Learning Preparation

The dataset is automatically checked for:

* `target`, `label`, `y`, `outcome`, `survived`
If found → train/test split
If not → index-based random split





If you want, I can **generate this as a README.md file** for download.
