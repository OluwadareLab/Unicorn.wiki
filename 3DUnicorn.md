# 3DUnicorn: 3D Genome Structure Reconstruction
3DUnicorn enhances 3D genome reconstruction from single-cell Hi-C data using blind super-resolution and optimization for accurate, high-resolution chromatin modeling.

---
## Features:
- **3DUnicorn:** 3D Genome Structure Reconstruction
  - Converts Hi-C matrices into 3D structural models
  - Optimization-based chromatin modeling
  - Outputs `.pdb` structures and quantitative metrics

## 📂 Folder Structure  

- **`examples/`**: Example input data and configurations for running 3DUnicorn.  
- **`src/`**: Python source code, including utilities for:  
  - Input processing  
  - Distance matrix conversion  
  - Structure optimization  
  - Output generation  
  - `generate_hr.py:` Generates high-resolution (HR) Hi-C images from low-resolution inputs.
  - `Image_to_hic.py:` Converts HR images to Hi-C contact matrices and tuple formats.
  - `main.py:` Runs the 3D genome reconstruction process using the generated Hi-C data.
- **`Scores/`**: Directory for saving results, including `.pdb` files.  

---

## 📊 Input File Format  

### 1️⃣ **Low-Resolution Image Input**

Format: .png

Description: Low-resolution Hi-C contact maps used for super-resolution processing.

### 2️⃣ **Tuple Input Format**  
 
Format: .txt

Description: A Hi-C contact file with rows in the following format:position_1 position_2 interaction_frequencies

---

## 🚀 Usage  

### 🐍 Step 1: Generate High-Resolution Hi-C Maps

1. Open the command line in the `src/` directory.
2. Execute the following command to generate high-resolution Hi-C images from low-resolution inputs:

```bash
python3 generate_hr.py --model_path /path/to/model.npz \
                        --data_path /path/to/low_res_image.png \
                        --output_path /path/to/save/high_res_image.png
```

**Arguments:**  
- `--model_path`: Path to the pre-trained model file (`.npz`).
- `--data_path`: Path to the low-resolution input image (`.png`).
- `--output_path`: Path to save the generated high-resolution image (`.png`).

- The pre-trained model is available on [Zenodo](https://zenodo.org/record/14750810).
- The dataset used for training is also available on [Zenodo](https://zenodo.org/record/14750810).

### 🐍 Step 2: Convert HR Images to Hi-C Matrices

After generating the HR image, the script automatically converts it into a Hi-C contact matrix and tuple format:

```bash
python3 Image_to_hic.py --image_path /path/to/high_res_image.png \
                        --hic_output_path /path/to/save/hic_matrix.txt \
                        --tuple_output_path /path/to/save/hic_matrix_tuple.txt
```

**Arguments:**  
- `--image_path`: Path to the high-resolution image (`.png`).
- `--hic_output_path`: Path to save the Hi-C contact matrix (`.txt`).
- `--tuple_output_path`: Path to save the Hi-C contact tuple matrix (`.txt`).

### 🐍 Step 3: Run 3D Genome Structure Reconstruction

1. Ensure the `parameters.txt` file is correctly configured.
2. Execute the following command to reconstruct the 3D genome structure:

```bash
python3 main.py --parameters ../examples/parameters.txt
```

---

## 🔧 Configuration (`parameters.txt`)

Define the following parameters in the `parameters.txt` file:

- **NUM:** Number of models to generate.
- **OUTPUT_FOLDER:** Path to save results.
- **INPUT_FILE:** Path to the Hi-C contact file (tuple matrix format).
- **CONVERT_FACTOR:** Distance conversion factor, calculated as `distance = 1 / (IF) ^ factor`.
  - If not specified, the program searches for the factor within `[0.1, 2.0]` (default step size: `0.1`).
- **VERBOSE:** `true` or `false` for controlling gradient output during optimization.
- **LEARNING_RATE:** Adjusts the optimization step size (max recommended: `1`).
- **MAX_ITERATION:** Maximum optimization iterations (may converge earlier).

---

🔍 Example

Refer to the examples/ folder for sample inputs of tuple format matrix file and configurations.

---
## 📤 Output

3DUnicorn generates the following files:

- `*.pdb`: 3D reconstructed genome structure files. Visualize using tools like PyMOL, Chimera, or GenomeFlow.
- `*_Finalscores.txt`: Summarizes the best model generated, including Spearman correlation, Pearson correlation, and other key metrics.
- `*_pearsoncorr.txt`: Lists the Pearson correlation values for all generated models.
- `*_rmsd.txt`: Contains the Root Mean Square Deviation (RMSD) values for all generated models.
d.txt: Contains the Root Mean Square Deviation (RMSD) values for all generated models.

