# Managing different python environments

* Either download anaconda3/miniconda3 (has both python 2 and 3 available) or use system anaconda.

1. Create a conda environment
   * `conda create --name <environment-name> python=<version:2.7/3.5>`
2. To create a requirements.txt file:
   * `conda list -e > requirements.txt` #Save all the info about packages to your folder
3. To export to yml file
   * ```
     conda activate <environment-name>
     conda env export | grep -v "^prefix: " > environment.yml
     ```
   **NB** the grep pipe removes your personal prefix from the file
4. Tidy up to save space
```bash
conda clean -t # Will remove tarballs
conda clean -p # Will remove packages
```
5. if you have multiple environments you made need a reminder of them:
`conda env list`
6. To save space you can remove and recreat the environment at a later date
`conda env remove --name myenv`
8. The environment can then be picked up again or shared via:
   * `conda env create -f environment.yml`