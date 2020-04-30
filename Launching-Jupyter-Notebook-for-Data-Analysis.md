To access the data in chinook, the server is set up to run Jupyter Notebook. However, you'll need to do a few things before launching a notebook.

## Creating an environment & with Python packages

1. Load Anaconda:

`module load lang/Anaconda3/5.3.0`

2. To create the environment within your home directory, including the installation of required packages for UAF Smoke data analysis:

`conda create -n newEnv xarray geos cartopy` 

3. Activate the environment and install ipykernel and jupyterlab:

`conda activate newEnv`
`conda install -c anaconda ipykernel`
`conda install -c conda-forge jupyterlab`

4. To install additional libraries as needed:

`conda install library`

5. Install ipykernel in new environment:

`python -m ipykernel install --user --name=newEnv`

Note: This [Medium article](https://medium.com/@nrk25693/how-to-add-your-conda-environment-to-your-jupyter-notebook-in-just-4-steps-abeab8b8d084) was helpful in figuring out how to [link a conda environment to Jupyter Notebook.

## Launching Jupyter Notebook

Here's how to launch the notebook. If you have just completed the steps above, you can skip steps 2, 3, & 4.

1. On local machine (NOT chinook): 
`ssh lklundell@chinook03.alaska.edu -NL 12345:localhost:23456`

2. Open another terminal, log in first with:
`ssh -Y lklundell@chinook03.alaska.edu`. 

3. Load environment:
`conda activate newEnv`

4. Load Anaconda:
`module load lang/Anaconda3/5.3.0`

5. Launch notebook:
`jupyter-notebook --no-browser --ip=0.0.0.0 --port 23456`

6. On local machine (NOT chinook):
Open a web browser
Copy the and paste `http://(chinook03.rcs.alaska.edu or 127.0.0.1):23456/?token=SOMETHINGHERE` line into a web browser and replace `(chinook03.rcs.alaska.edu or 127.0.0.1)` with `localhost`, and `23456` with `12345`

7. Once there, you can create a new file, but be sure it's chosen your environment as the kernel.
![Kernel](https://miro.medium.com/max/1400/1*QpkEdJSnvDDhIWRIxGMr5A.png)