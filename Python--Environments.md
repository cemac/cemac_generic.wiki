# Managing different python environments

* Either download [anaconda3](https://www.anaconda.com/distribution/#linux)/[miniconda3](https://conda.io/en/latest/miniconda.html) (has both python 2 and 3 available) or use system anaconda (requires some extra configuration to allow working with user home dir rather than system.

1. Create a conda environment
   * `conda create --name <environment-name> python=<version:2.7/3.7>`
2. Activate and install packages e.g:
```bash
conda activate <environment-name>
conda install netcdf4
conda install -c conda-forge iris
```
2. To create a requirements.txt file if using github (allows github picks up dependencies):
   * `conda list -e > requirements.txt` # Save all the info about packages to your folder
3. To export to yml file (so that others can use the same environment)
   * ```
     conda env export | grep -v "^prefix: " > environment.yml
     ```
   **NB** the grep pipe removes your personal prefix from the file

   **NB** conda must be the latest version (bug in the previous version missed pip packages)
4. Tidy up to save space
```bash
conda clean -t # Will remove tarballs
conda clean -p # Will remove packages
```
5. if you have multiple environments you made need a reminder of them:
`conda env list`
6. To save space you can remove and recreate the environment at a later date
`conda env remove --name myenv`
8. The environment can then be picked up again or shared via:
   * `conda env create -f environment.yml`