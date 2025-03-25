# 3DUnicorn: 3D Genome Structure Reconstruction

3DUnicorn enhances 3D genome reconstruction from single-cell Hi-C data using blind super-resolution and optimization for accurate, high-resolution chromatin modeling.

---

## Step 1: Change Directory from Unicorn Home to 3D Unicorn Folder

> `cd 3DUnicorn/`

📂 Folder Structure  
Below is the File Structure inside the 3DUnicorn Directory

- **`Reproducibility/`**: Folder containing TM-score analysis results for 3DUnicorn vs SCL models.  
- **`examples/`**: Example input data and configurations for running 3DUnicorn.  
- **`src/`**: Python source code, including utilities for:  
  - Input processing  
  - Distance matrix conversion  
  - Structure optimization  
  - Output generation  
- **`src/Scores/`**: Directory for saving results, including `.pdb` files.
- **`requirements.txt`**: Python Dependencies

---

## Step 2: Input File Format  

3D Unicorn accepts a Tuple Input Format: A Hi-C contact file with rows in the following format:  
`position_1 position_2 interaction_frequencies` 

## Step 3: Running 3DUnicorn for 3D Chromosome Structure Reconstrcution

**1. Navigate to the `src/` directory using the command:**

> ```bash
> cd src

**2. To perform 3D structure reconstruction, input parameters must be provided by modifying the parameters.txt file.**

For example: `../examples/parameters.txt`

* Define the following parameters in the parameters.txt file:*
* NUM: Number of models to generate.
* OUTPUT_FOLDER: Path to save results.
* INPUT_FILE: Path to the Hi-C contact file (tuple format).
* MODEL_PATH: Path to the pre-trained model in .pytorch format
* CONVERT_FACTOR: distance = 1 / (IF) ^ factor		
* The program searches for factor within [0.1, 2.0] (default step size: 0.1) if not specified.
* VERBOSE: true or false for controlling gradient output during optimization.
* LEARNING_RATE: Adjust the optimization step size (max recommended: 1).
* MAX_ITERATION: Maximum optimization iterations (may converge earlier).

**Note:** 
* The Hi-C input file is the path to a RAW (unenhanced) scHi-C contact map data. 
* The Model path is the path to a trained scUnicorn model.

**Configuration (parameters.txt):**
* Modify **MODEL_PATH** parameter. Provide model path: `./../../ScUnicorn/checkpoint/scunicorn_model.pytorch`
* Modify **INPUT_FILE** parameter. Provide input file: `./../../ScUnicorn/data/mouse_test_data/chr11_500kb.txt`
 

  
**3. Running 3DUnicorn**
> ```bash
> python3 main.py --parameters ../examples/parameters.txt


**4. Output**

3DUnicorn generates the following files:
* *.pdb: 3D reconstructed genome structure. Visualize using tools like PyMOL, Chimera, or GenomeFlow.
* *_Finalscores.txt: Summarizes the best model generated, including Spearman correlation, Pearson correlation, and other key metrics.
* *_pearsoncorr.txt: Lists the Pearson correlation values for all generated models.
* *_rmsd.txt: Contains the Root Mean Square Deviation (RMSD) values for all generated models.
* *_enhanced.txt: Contains enhanced matrix file.



