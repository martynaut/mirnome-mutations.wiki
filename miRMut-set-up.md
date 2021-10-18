## Downloading GitHub repository and installing dependencies

Instructions presented below were tested on Ubuntu (version 20.04.3 LTS) and MacOS (version Big Sur).

1. Open a terminal and navigate to chosen directory where you want to download the repository.

2. Clone the repository

`git clone git@github.com:martynaut/mirnome-mutations.git`

You will need to have already set up ssh connection. To do that please refer to [GitHub documentation](https://docs.github.com/en/authentication/connecting-to-github-with-ssh).

3. Navigate to mirnome-mutations repository

`cd mirnome-mutations`

4. Install required libraries (please note that we recommend using Python 3.8 or Python 3.7 and we recommend using virtual environment. For example you can use [conda](https://conda.io/projects/conda/en/latest/user-guide/concepts/environments.html#virtual-environments) to create a virtual environment with specific Python version). 

`pip install -r requirements.txt`


## Using conda environment

1. Download and install conda (for details please see https://conda.io/projects/conda/en/lat-
est/user-guide/install/index.html)

2. Create a new conda environment with Python 3.8:

`conda create --name mirmut_env python=3.8`

3. Activate virtual environment

`conda activate mirmut_env`

4. Install all needed libraries from requirements file (working directory needs to be the repository folder)

`pip install -r requirements.txt`

5. Perform all needed analyses using miRMut

6. After working with miRMut deactivate virtual environment

`conda deactivate`

Next time using miRMut, the user only needs to activate the environment (step 3), run analyses (step 5), and deactivate the environment (step 6).

## Using Docker image

Alternatively, the user can use the provided Docker image. The latest Docker image can be found in the Dockerhub: [https://hub.docker.com/repository/docker/martynaut/mirmut](https://hub.docker.com/repository/docker/martynaut/mirmut). Please note that the latest tag can be checked in [docker-compose.yml file](https://github.com/martynaut/mirnome-mutations/blob/master/docker-compose.yml#L5).

The Docker image contains Python 3.8 with all required Python libraries installed, including ViennaRNA. 

We recommend using docker-compose.yml file to easily run the Docker image and to automatically copy the output files to the host location. Example [docker-compose.yml file](https://github.com/martynaut/mirnome-mutations/blob/master/docker-compose.yml) is available within the miRMut GitHub repository.

To use Docker image you need to have [Docker](https://www.docker.com/) installed.

First, download Docker image:

`docker pull martynaut/mirmut:buildx-latest`

Using the docker-compose.yml file, the Docker image can be run from the repository folder using a command:

`docker-compose run app`

The docker image should run with bash. To test the scripts, the user may run test script:

`./run_test.sh`

To be able to use files from host location within Docker container, the user need to modify docker-compose.yml prior to running Docker container adding relevant volume with location of input files. Example volume for output is shown in [line 7 of example docker-compose.yml file](https://github.com/martynaut/mirnome-mutations/blob/master/docker-compose.yml#L7).

Note that `app_user` is a user name within the prepared Docker container.

Docker image was prepared with amd64 and arm64 architecture and was tested on MacOS and Ubuntu systems.
