# Interacting with JupyterLab / Docker every day

You'll need some special commands in order to actually use the JupyterLab in Docker.

These commands assume that you:
- Already have Docker running.
- Have at some point previously [build and brought up JupyterLab](https://github.com/mtholyoke/docker-data-science-environment/tree/main/environment#building-starting-and-stopping-a-container) for your environment.
- [Know the `SERVICE_NAME`, `CONTAINER_NAME`, and `PORT_NUMBER` for your project](/mtholyoke/docker-data-science-environment/wiki#getting-your-service-name-container-name-and-port).
- Have opened a shell and `cd`ed to the root directory for this project, which is the directory in which this file resides.


## Stop and start JupyterLab

[Instructions on stopping and starting JupyterLab can be found here](https://github.com/mtholyoke/docker-data-science-environment/tree/main/environment#building-starting-and-stopping-a-container).

## View the Docker container logs

1. To view the Docker container logs, at the command line:
    ```bash
    docker logs -f CONTAINER_NAME
    ```

    If you have trouble with this command, [double check your container name](https://github.com/mtholyoke/docker-data-science-environment/wiki#getting-your-service-name-container-name-and-port).

1. You can exit the logs using the key command `control+c` (also sometimes written as `^C`).



## Add packages and extensions


### Python package requirements

1. In `environment/requirements.txt`, add the package and version. This is a classic [`requirements.txt`](https://pip.pypa.io/en/stable/reference/requirements-file-format/):
    ```python
    packageName==packageVersion
    ```
1. [Install packages and extensions](#install-packages-and-extensions).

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

You need to [rebuild the container](https://github.com/mtholyoke/docker-data-science-environment/tree/main/environment#building-starting-and-stopping-a-container) in order for package changes to take effect.
