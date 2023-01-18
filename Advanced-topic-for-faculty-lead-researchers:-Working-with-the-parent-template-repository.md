# So how does this repository relate to my project repository?

If you [created your project repository using the instructions in this wiki](https://github.com/mtholyoke/docker-data-science-environment/wiki/Faculty-Lead-researchers:-Setting-up-a-new-project-environment-to-share-amongst-a-research-team), then your project repository remains connected to this parent template repository. This article called [Propagating Git Template Changes Downstream](https://www.mslinn.com/blog/2020/11/30/propagating-git-template-changes.html) has a visual representation that might help conceptualize the connections. 
![](https://www.mslinn.com/blog/images/gitTemplates/gitTemplates.webp)

In this image:
1. The "hosted upstream repository" is this parent repository, as hosted on GitHub
1. The "local upstream repository" isn't something that researchers will ever see or interact with. This is where LITS works when making changes to the parent repository.
1. The "hosted downstream repository" is your project repository, as hosted on GitHub, GitLab, etc.
1. The "local downstream project repository" is the version of your project repository as it exists on a researcher's computer.
1. For our implementations of this, we use `template` instead of `upstream`, so `git pull upstream` becomes `git pull template`.

You may decide that your project works fine as-is and never interact with this parent repository again -- if so, you do not need to worry about the rest of this article. However, if the parent repository changes and you want to bring those changes into your project repository, you can.

# Pulling changes from the parent template into your project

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



# Pushing changes to the parent template

1. You can't. [Open an issue on the template repository](https://github.com/mtholyoke/docker-data-science-environment/issues) to inquire about global changes.

