# Context

This is a centralized project managed by LITS that provides a Dockerized environment for research projects to use as a starting template that that can be extended. 


# Requirements

Researchers should be able to:
- Add their required Python/R packages and/or application extensions to Jupyter
- Use the Jupyter UI to develop and run their notebooks
- Access datasets within the Jupyter UI
- Track changes to their notebooks and datasets
- Share their notebooks with other researchers
- Publish their environment in a reproducible way
- Stop and start the Docker container in a reasonable time period; building the container may take longer
- Ideally, also pull any changes from this parent repository into their child projects if needed

# docker-data-science-environment/README.md

# Docker for Data Science environment

This project was developed in response to [a request from the Mount Holyoke College Sociology Data Lab ](https://docs.google.com/document/d/1aEAwJX2ccDEbcrMphFKG6Z8XaFU-yQ4xG-hqFXWdCT0/edit) for assistance in creating a standardized and reproducible data science research environment. 

The template repository was developed by [Abby Drury](https://lits.mtholyoke.edu/about-lits/staff/abby-drury) in the [Academic Technologies department in LITS](https://lits.mtholyoke.edu/about-lits/departments/technology-infrastructure-systems-support/academic-technologies) in consultation with [Benjamin Gebre-Medhin](https://www.mtholyoke.edu/directory/faculty-staff/benjamin-gebre-medhin) from the Department of Sociology and Anthropology and the Data Science Committee.



## Implementation notes

This project is set up to save the environment (JupyterLab, notebooks, and R/Python packages) for the project. It is _not_ set up to keep autosave information or other [dotfiles](https://en.wikipedia.org/wiki/Hidden_file_and_hidden_directory) that are understood as incidental and unrelated to the reproducibility of the research results.

There is more detail on the Docker environment and for more details on prerequisites for the environment in [the environment README](environment/README.md).


### A warning on documentation stubs

The `analysis` and `data` directories also have their own READMEs. Please be sure to update them to reflect your project.


### JupyterLab

This repository provides the scaffolding for a Docker-based JupyterLab service/container based on the [`jupyter/datascience-notebook`](https://jupyter-docker-stacks.readthedocs.io/en/latest/using/selecting.html#jupyter-datascience-notebook) image.



## Getting started

- Need to create a new project? [Set up a brand new environment and repository from this template for your project / team](SETTING-UP-YOUR-PROJECT.md).

- Someone already set up an environment for your project? Clone their repository, then [build and bring up JupyterLab](SETTING-UP-YOUR-PROJECT.md#3-build-and-bring-up-jupyterlab).

- Previously cloned the repository for your project and just need a refresher? Check out the [quickstart guide](QUICKSTART.md).

- Already have a cloned project and want to pull in more recent changes from the template repository? Take a look at [the instructions for working with the template repository](ADVANCED-WORK-WITH-PARENT-TEMPLATE.md)



## Working with this documentation

Ideally, references to `SERVICE_NAME`, `CONTAINER_NAME`, and `PORT_NUMBER` will be updated when [each project is set up](SETTING-UP-YOUR-PROJECT.md#4-update-references-in-the-documentation).


### Getting your service name, container name, and port

Throughout the [QUICKSTART document](QUICKSTART.md), you wil see references to `SERVICE_NAME`, `CONTAINER_NAME`, and `PORT_NUMBER`. In your project repository, you may wish to find and replace these references with the relevant values for readability.

#### Finding the SERVICE_NAME

This is in `environment/compose.yml` file, right under the `services:` key. 

In the template repository, `SERVICE_NAME` is `datascience-notebook` and is found on line 3 of the file.

#### Finding the CONTAINER_NAME

Find your container's name using `docker container ls`. The container name will be in the last column and should contain `SERVICE_NAME`. 

Note that, depending on your computer, Docker may use hyphens (`-`) or underscores (`_`) in container names. This means that the container name could be slightly different amongst your team.

In the template repository, `CONTAINER_NAME` is something like `environment_datascience-notebook_1` or `environment-datascience-notebook-1`.

#### Finding the PORT_NUMBER

This is in `environment/compose.yml` file under the `ports:` key, and is the first value in the colon (`:`) separated port numbers.

In the template repository, `PORT_NUMBER` is `10000` and is found on line 9 of the file.




## Project structure


### `analysis/`

This is where your analysis should go. These files are shared between the Docker container and your computer/the host machine, and are visible in JupyterLab. Any data that should _not_ be committed to the repository should be ignored using `data/.gitignore`.


### `data/`

This is where your data should go. These files are shared between the Docker container and your computer/the host machine, and are visible in JupyterLab. Any data that should _not_ be committed to the repository should be ignored using `data/.gitignore`.


### `environment/`

This is where the Docker, Python package, and Jupyter server configuration live. You can generally ignore most of it, but there are 4 files to be aware of.

- Python packages are specified in `environment/requirements.txt`. See [Python package requirements](QUICKSTART.md#python-package-requirements) for more details.
- R packages are specified in `environment/r-packages.R`. See [R package requirements](QUICKSTART.md#r-package-requirements) for more details.
- JupyterLab extensions are specified in `environment/jupyter-extensions.csv`. See [JupyterLab extension requirements](QUICKSTART.md#jupyterlab-extensions) for more details.
- Jupyter server configuration can be managed in `environment/jupyter_server_config.py`. You probably won't need to modify this, but it's good to know about.


### `README.md`

You're looking at it right now. :)


### `ADVANCED-WORK-WITH-PARENT-TEMPLATE.md`

This contains instructions on interacting with the parent template from an existing child project.


### `QUICKSTART.md`

This contains reminders of how to interact with your environment.


### `SETTING-UP-YOUR-PROJECT.md`

This contains instructions on how to clone the template repository, create and connect your own GitHub repository to your project, customize your environment, and build / bring up JupyterLab for the first time.

# SETTING-UP-YOUR-PROJECT.md

# Setting up a project / environment

To set up a project that you can share amongst your team using GitHub, there are a few steps that you need to take.



## Prerequisites

1. You must have a GitHub account, and your GitHub account must have access to [the template repository](https://github.com/mtholyoke/docker-data-science-environment/). 
    1. If you're reading this, you're all set.
    1. If you need access to this repository, contact the [Academic Technologies department in LITS](https://lits.mtholyoke.edu/about-lits/departments/technology-infrastructure-systems-support/academic-technologies).
1. This guide assumes that you have a command-line interface that can run `bash` commands, including `git`. 
    1. Macs ship with an application called Terminal. Terminal should come with Git already installed.
    1. Windows machines will need a Git client, we recommend [Git for Windows](https://gitforwindows.org/).
    1. Most Linux distros will ship with some kind of command-line application. They also often ship with Git installed.



## 1. Initially cloning the template to a your own project

1. On your computer, choose where you will save this project. In your command-line interface/terminal, change to the place where you will save the project (eg `~/Projects`):
    ```bash
    cd ~/Projects
    ```

1. Decide on a machine-readable project name. Do not use spaces in the name, instead use hyphens (`-`) or underscores (`_`). Choose something relevant to your project. Use this value in place of `your-project-name` going forward.

1. Clone the parent template into a directory named for your project:
    ```bash
    git clone git@github.com:mtholyoke/docker-data-science-environment.git your-project-name
    ```

    If this fails, contact the [Academic Technologies department in LITS](https://lits.mtholyoke.edu/about-lits/departments/technology-infrastructure-systems-support/academic-technologies) to troubleshoot your access to the repository.

1. Change directory into your project:
    ```bash
    cd your-project-name
    ```

1. In your project, rename the template repository's origin for clarity:
    ```bash
    git remote rename origin template
    ```

    This is the connection to the template repository on GitHub

1. Disallow pushing from your project to the template repository:
    ```bash
    git remote set-url --push template no_push
    ```

    You won't have permissions to push to the template repository anyway, but this makes it even more explicit.

1. [Create an empty repository on Github for your project](https://github.com/new). 

    Use `your-project-name` as the name of the repository, and don't add a `README` file or `.gitignore` files when doing creating the repository. 

1. Connect your local project to that new, empty repository at GitHub:
    ```bash
    git remote add origin git@github.com:you/your-project-name.git
    ```
    You can find what to use for `git@github.com:you/your-project-name.git` by visiting your new project repository on github.com and clicking on the green "<> Code" button. Your repository's information will be found in the text field on the "SSH" tab of the "Clone" pane.

1. Ensure that the default branch of your project is named `main`:
    ```bash
    git branch -M main
    ```
  
1. Push your branch to your new repository at GitHub:
    ```bash
    git push -u origin
    ```



## 2. Configure your specific environment

1. Before you [build and bring up JupyterLab](#3-build-and-bring-up-jupyterlab), edit `environment/compose.yml` and change:
    1. The service name from `datascience-notebook` to something else, possibly `your-project-name` for simplicity. This will be the base of the Docker container's name. Do not use spaces, instead use hyphens (`-`) or underscores (`_`).
    1. The first half of the port entry from `10000` to something else - I suggest incrementing by one each time (eg `10001`, `10002`, etc).



## 3. Build and bring up JupyterLab 

These commands assume that you:
- Already have Docker running.
- Have opened a shell and `cd`ed to the root directory for this project, which is the directory in which this file resides.


At the command line:
```bash
docker compose -f environment/compose.yml build
docker compose -f environment/compose.yml up -d
```

When you bring up JupyterLab, you may see this warning. That's okay, you can ignore it.
```bash
WARN[0000] Found orphan containers ([<some_container_name>]) for this project. If you removed or renamed this service in your compose file, you can run this command with the --remove-orphans flag to clean it up. 
```

## 4. Update references in the documentation

1. In the [QUICKSTART file](QUICKSTART.md), find and replace `SERVICE_NAME`, `CONTAINER_NAME`, and `PORT_NUMBER` with the appropriate values. Guidance on how to find those values is located in the main [README.md](README.md#working-with-this-documentation).

1. In the ["Need more help?" section of the QUICKSTART file](QUICKSTART.md#need-more-help), update the project sponsor contact information.



## 5. Add packages and extensions to your JupyterHub environment

This is a good time to [specify your packages and extensions](QUICKSTART.md#add-packages-and-extensions) and [install those packages and extensions](QUICKSTART.md#install-packages-and-extensions), if you already know what you need.



## 6. Preserve your new project / environment

1. Add and commit the changes to your project:
    ```bash
    git add .
    git commit -m "Made changes"
    ```

1. Push the local changes to your project up to your repository on GitHub:
    ```bash
    git push -u origin
    ```

This makes the current state of your environment available to other collaborators on your GitHub repository.



## 7. Use JupyterLab

See [interacting with JupyterLab / Docker every day](QUICKSTART.md#interacting-with-jupyterlab--docker-every-day).



# QUICKSTART.md

# Quickstart 


## Need more help?

While we endeavor to make this documentation as helpful as possible, sometimes documentation is not enough.

- For assistance with a specific environment that uses this template repository, contact [your project sponsor](#contact-info-here).

- For assistance with the template repository, contact the [Academic Technologies department in LITS](https://lits.mtholyoke.edu/about-lits/departments/technology-infrastructure-systems-support/academic-technologies).



## Interacting with JupyterLab / Docker every day

You'll need some special commands in order to actually use the JupyterLab in Docker.

These commands assume that you:
- Already have Docker running.
- Have at some point previously [build and brought up JupyterLab](SETTING-UP-YOUR-PROJECT.md#3-build-and-bring-up-jupyterlab) for your environment.
- Know the `SERVICE_NAME`, `CONTAINER_NAME`, and `PORT_NUMBER` for your project OR someone has already updated these directions to fill in these references.
- Have opened a shell and `cd`ed to the root directory for this project, which is the directory in which this file resides.



### Stop JupyterLab

1. **IMPORTANT:** Before you stop JupyterLab, make sure that you've [added any new packages or extensions to the configuration](#add-packages-and-extensions). If you've made changes to packages or extensions directly in JupyterLab without migrating those changes to the configuration, you will not be able to share those changes and may lose those changes yourself.

1. To stop the JupyterLab Docker container, at the command line:
    ```bash
    docker compose -f environment/compose.yml stop
    ```


### Start JupyterLab after stopping it

1. To start the JupyterLab Docker container, at the command line:
    ```bash
    docker compose -f environment/compose.yml start
    ```

1. When it's done spinning up, the container will be accessible at `http://localhost:PORT_NUMBER/` (eg. http://localhost:10000).


### View the Docker container logs

1. To view the Docker container logs, at the command line:
    ```bash
    docker logs -f CONTAINER_NAME
    ```

    If you have trouble with this command, [double check your container name](README.md#finding-the-container_name).

1. You can exit the logs using the key command `control+c` (also sometimes written as `^C`).



## Add packages and extensions


### Python package requirements

Python package requirements can be specified in `environment/requirements.txt`. This is a classic [`requirements.txt`](https://pip.pypa.io/en/stable/reference/requirements-file-format/).

For reproducibility, you should specify the version of the package to the exact version you are using when you add packages to the requirements file:
```python
packageName==packageVersion
```

If you change the requirements, you will need to [install packages and extensions](#install-packages-and-extensions) in order for those changes to take effect.


### R package requirements

1. Find the package on cran.r-project.org (eg: https://cran.r-project.org/package=XML)
1. Find the appropriate version of the package, either in the "Package source" link or on the "Old sources" archive page.
1. In `environments/r-packages.R` add the package name and version on a new line:
    ```R
    if (! require("XML") || packageVersion("XML") != "3.99.0.3") { install_version("XML", version="3.99.0.3") }
    ```
    This checks whether the package is already installed and at the proper version, and installs it if it is missing or at the wrong version.
1. [Install packages and extensions](#install-packages-and-extensions).

**HINT:** If the most recent version of the package won't install, you can figure out the most recent compatible version by running `packages.install("package-name")` in an R notebook in JupyterLab, then running `packageVersion("package-name")`. Then, be sure to find that version on cran.r-project.org and add that version of the package to `environments/r-packages.R`.


### JupyterLab extensions

1. Find the extension and version that you want.
1. Add the extension name and version to `environment/jupyter-extensions.txt` as a new line.
    1. If the extension can be installed successfully via `pip`, use the following syntax:
        ```csv
        ipympl,0.9.2
        ```
    1. If the extension cannot be installed using `pip` or otherwise must be installed using `jupyter labextension install`, use the following syntax:
        ```csv
        jupyterlab-spreadsheet,0.4.1,manual
        ```
1. [Install packages and extensions](#install-packages-and-extensions).


### Install packages and extensions

To install packages and extensions, you must [rebuild and restart the container](SETTING-UP-YOUR-PROJECT.md#3-build-and-bring-up-jupyterlab).



# ADVANCED-WORK-WITH-PARENT-TEMPLATE.md

# Working with the parent template

Occasionally, the template repository may change. If it does, you can elect to ignore the changes, or you can elect to bring those changes into your project.



## Pulling changes from the parent template into your project

1. Change directory into your project:
    ```bash
    cd your-project-name
    ```

1. Pull the `main` branch of the template repository into your local copy of your project:
    ```bash
    git pull --no-rebase template main
    ```

1. If there are merge conflicts, resolve them in your favorite text editor, then commit the changes to your project:
    ```bash
    git commit
    ```

1. Push the changes to your project up to your repository on GitHub:
    ```bash
    git push -u origin
    ```



## Pushing changes to the parent template

1. You can't. [Open an issue on the template repository](https://github.com/mtholyoke/docker-data-science-environment/issues) to inquire about global changes.



# Environment/README.md

# Docker-based Data Science environment

This project was developed in response to [a request from the Mount Holyoke College Sociology Data Lab to LITS](https://docs.google.com/document/d/1aEAwJX2ccDEbcrMphFKG6Z8XaFU-yQ4xG-hqFXWdCT0/edit) for assistance in creating a standardized and reproducible data science research environment.


## Prerequisites

This project requires you to install [Docker](https://www.docker.com/), and uses Docker Compose. 

Please ensure that your version of Docker includes Docker Compose version 2.0+. If you have a recentish version of Docker, you probably already do. You can check this by running `docker compose version`.


### Very basic Docker level-setting

[Docker](https://simple.wikipedia.org/wiki/Docker_(software)) is a technology that bundles a software program with all of the other software that application needs to run, such as an operating system, third-party software libraries, etc (hat tip: Simple Wikipedia).

A Docker _service_ is provided by one or more Docker _containers_ that run some application code. A Docker _container_ is created based on a Docker _image_.

#### What? 

When this document refers to the "container", it means "the instance of JupyterLab that is running in Docker on your computer/host machine". 

The concept of a Docker image is a little bit more complicated, but it's basically a blueprint that Docker uses when instantiating/creating a container. An image is typically defined in a file called `Dockerfile`. A `Dockerfile` can begin by including another image as its base that it then extends to add additional functionality (ours does this). 

The `Dockerfile` can be further configured by adding another file to enable the `docker compose` tool, which is typically named `compose.yml`. 

`docker compose` is a tool that is (now) included with a basic Docker installation that provides some additional scaffolding around the base `docker` commands to make things a little easier to deal with.

You can find out more about the specific files in the ["Project structure"](#project-structure) section of this document and in the comments within each file.

##### But you also mentioned Docker services earlier, what are those?

There is another thing called a Docker _service_. We have a pretty simple Docker use-case (in that we're probably not going to need highly scalable deployment), so we will probably run a single _service_ that runs in a single _container_ that is based on a single _image_. 

You can understand _services_ and _containers_ as basically identical for now.


###### But what _are_ they?

You could use Docker Swarm/Kubernetes/etc to run multiple Docker _containers_ that all use the same Docker _image_ -- together, those containers each provide distributed access to a Docker _service_. This means that in a Swarm/Kubernetes installation, a single service could have multiple containers handling requests in parallel. The collections of identical containers have different names in Swarm and Kubernetes ("pods", "swarms", etc). 

Kubernetes and Docker Swarm are ways to orchestrate your containers and they automagically manage request loads and spin up/cull containers and their associated resources as needed.

However, that level of complexity is likely unnecessary for this use.


## Structure


### `compose.yml`

This file defines the configuration for the Docker part of the environment. The container is based on the [`jupyter/datascience-notebook`](https://jupyter-docker-stacks.readthedocs.io/en/latest/using/selecting.html#jupyter-datascience-notebook) image, maps the project directory on your host machine to `/home/jovyan` in the container, and runs `finish-setup.sh`.


### [`requirements.txt`](requirements.txt), [`r-packages.R`](r-packages.R), and [`jupyter-extensions.csv`](jupyter-extensions.csv)

This is where you specify what packages need to be installed.


### [`install-jupyter-extensions.sh`](install-jupyter-extensions.sh)

This script installs the JupyterLab extensions, and is run by the `Dockerfile`.


### [`jupyter_server_config.py`](jupyter_server_config.py)

This is where you can make changes to the Jupyter server configuration. By default, it sets the JupyterLab UI to launch in the `analysis` folder of the main project and removes server authentication since this project is only meant to be run on a researcher's computer and not in a shared or production environment.

# Data/README.md

This is where your data should live. Within JupyterLab, you will see this available as `data/`.


## **TODO**
Researchers should explain any further structure or details about this area of the project here.



## File structure

These files are shared between the Docker container and your computer/the host machine.


### `.gitignore`

A classic [`.gitignore`](https://git-scm.com/docs/gitignore) file for specifying what files Git should consider as not eligible for version control. This is how we exclude autosave information from our repository.

# Analysis/README.md

This is where your notebooks should live.



## **TODO**
Researchers should explain any further structure or details about this area of the project here.


## File structure

These files are shared between the Docker container and your computer/the host machine.

Autosave files found `.ipynb_checkpoints/` are not available to version control in Git. You must be sure to save your work in JupyterLab prior to adding your changes to Git.


### `.gitignore`

A classic [`.gitignore`](https://git-scm.com/docs/gitignore) file for specifying what files Git should consider as not eligible for version control. This is how we exclude autosave information from our repository. We also ignore the symlink to `data/` -- that is automatically rebuilt at need when the container is built.


### `demo-notebooks`

These contain demo code and may be removed by the researcher.

#### `demo-notebooks/get-url-in-python.ipynb`

This notebook uses Python to retrieve a given URL (google.com), print the HTML response code, and then print the HTML contents of that URL.

#### `demo-notebooks/hello-world-in-r.ipynb`

This notebook uses R to execute a classic "hello world" program.

