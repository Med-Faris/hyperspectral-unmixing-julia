# Hyperspectral image unmixing - parallel computing in Julia

Mini project of the Numerical Methods course (TAF MCE, IMT Atlantique).

For each pixel of a hyperspectral image (300 x 300 pixels, 255 bands), we estimate the proportions of 4 materials (gravel, grass, soil, trees) with a projected gradient algorithm. Serial and parallel (`pmap`) versions are compared.

Everything is in [`Project_unmixing.ipynb`](Project_unmixing.ipynb), with the results already displayed.

## Run the notebook

1. Install [Julia](https://julialang.org/downloads/) (tested with 1.13) and Jupyter, or VS Code with the Jupyter extension.
2. Put `project_data.mat` in this folder. It is not in the repository because of its size (93 MB): take it from `data_project_nummet.zip`, given with the course.
3. In this folder, install the packages and the Jupyter kernel:

   ```
   julia --project=. -e 'using Pkg; Pkg.instantiate(); using IJulia; installkernel("Julia","--project=@.")'
   ```

4. Open the notebook, select the Julia kernel and run the cells in order (about 7 minutes).

The notebook uses 8 workers: change `CPU_CORES` to the number of physical cores of your computer. Part V.b also uses `KK = [1,2,4,6,8]`, whose values must not be larger than `CPU_CORES`.
