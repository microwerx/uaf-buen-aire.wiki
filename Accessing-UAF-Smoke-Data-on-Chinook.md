## Request Access

Dr. Mao (or other Principal Investigator) will initiate the request then user will need to [request through RCS](https://www.gi.alaska.edu/form/user-account-application-rcs-)

Host: chinook.alaska.edu (but access to chinook03 was used in examples below)

Username: \<UAF username\> but lklundell will be used for the examples below

Password: Your UA password used for EDIR, Blackboard, UAOnline, et cetera.

Default UNIX Group: wldfire

## Logging in

RCS provides this [documentation](https://uaf-rcs.gitbook.io/uaf-rcs-hpc-docs/hpc) on logging in. Additional resources for navigating a Linux environment and command line can be found [here](https://software-carpentry.org/lessons/).

When logged in, the default path is /home/<uausername> but the data is in `/import/c1/WLDFIRE/UAFSmoke`.

`ssh lklundell@chinook03.alaska.edu`

To view the data:

`cd ../../import/c1/WLDFIRE/UAFSmoke`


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


See [Launching a Jupyter Notebook](https://github.com/microwerx/uaf-buen-aire/wiki/Launching-Jupyter-Notebook-for-Data-Analysis) for next steps.

