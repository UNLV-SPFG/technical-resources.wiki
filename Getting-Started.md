Beginners should start here and follow the topics below in order, skipping familiar or completed steps as needed.

# [GitHub](https://github.com/)
1. [Create a GitHub account](https://github.com/join) if you haven't already.
2. Once logged in, you can [_fork_](https://guides.github.com/activities/forking/) this repository, or "_repo_", by clicking the __Fork__ button in the header (usually upper-right) of [this repo](https://github.com/UNLV-SPG/technical-resources).
Your fork is where you can make and upload changes that you can later propose to our main repo by [making a _pull request_](https://docs.github.com/en/get-started/quickstart/contributing-to-projects#making-a-pull-request).
For more information, see [GitHub Docs](https://docs.github.com/en) on [Contributing to projects](https://docs.github.com/en/get-started/quickstart/contributing-to-projects/).
3. For those new to the [_Git_](https://git-scm.com/) version-control system, we recommend using [GitHub Desktop](https://desktop.github.com/) (macOS and Windows only) to [_clone_](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) your forked repo to your local PC.
For more information, see [Installing and configuring GitHub Desktop](https://docs.github.com/en/desktop/installing-and-configuring-github-desktop), our [Cloning](#cloning-a-repository) subsection below, and [GitHub Docs](https://docs.github.com/en) on [Cloning a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository).
4. Learn the [GitHub flow](https://docs.github.com/en/get-started/quickstart/github-flow) to see how and why GitHub is used to develop code and online [OpenCourseWare](https://en.wikipedia.org/wiki/OpenCourseWare).
5. For additional introductory topics, see
   - GitHub's complete [Quickstart](https://docs.github.com/en/get-started/quickstart) guide, including a [Hello World](https://docs.github.com/en/get-started/quickstart/hello-world) exercise to ceate your own repository and commit changes.
   - [GitHub Learning Lab's](https://lab.github.com/), 8 step, 1 hr [Introduction to GitHub](https://lab.github.com/githubtraining/introduction-to-github).

## Cloning
When you [_clone_](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository) using Git (e.g., this repo, or your own fork), you create a local, asynchronous copy of a GitHub repo on your PC that you can modify (e.g., add, edit, or remove files).
These local modifications can then be _staged_ as individual [_commits_](https://docs.github.com/en/pull-requests/committing-changes-to-your-project/creating-and-editing-commits/about-commits), and later [_pushed_](https://docs.github.com/en/desktop/contributing-and-collaborating-using-github-desktop/making-changes-in-a-branch/pushing-changes-to-github) (i.e., uploaded and/or written) to the [_remote_](https://docs.github.com/en/get-started/getting-started-with-git/about-remote-repositories) ("upstream") source from which the clone was made, provided you have the necessary write permissions (this is always the case for your own forks and repos).
As recommended in Step 3 above, [GitHub Desktop](https://desktop.github.com/) provides an easy-to-use, graphical interface for the vast majority of common Git commands and tasks, including cloning (`git clone`); see [Cloning and forking repositories from GitHub Desktop](https://docs.github.com/en/desktop/contributing-and-collaborating-using-github-desktop/cloning-and-forking-repositories-from-github-desktop) for more information.
Alternatively, if you have [`git`](https://git-scm.com/) installed, you can clone your fork of this repo to your current local directory (see [`pwd`](https://en.wikipedia.org/wiki/Pwd)) via the command line interface (CLI) or terminal using,
```bash
git clone https://github.com/$USER/technical-resources.git
```
where `$USER` is your GitHub username.

## Syncing your branch
Whenever new commits (e.g., scripts or other content) are added to this repo (i.e., the `upstream/main` relative to your fork), you can _re-sync_ your fork using GitHub Desktop as follows:
1. Below the top menu bar, click the __Fetch origin__ button; this will check for any recent changes made to this `upstream` repo.
2. From the top menu bar, click __Branch__>__Merge into current branch...__ (`Ctrl+Shift+M`)
3. Under the section __Other branches__, select "upstream/master" and click the button at the bottom "Merge __upstream/main__ into __master__".
4. For more information, or if you run into any issues (e.g., there are "merge conflicts"), see [Merging another branch into your project branch](https://docs.github.com/en/desktop/contributing-and-collaborating-using-github-desktop/syncing-your-branch#merging-another-branch-into-your-project-branch).

## Pull Requests (PRs)
* See [About pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests).
* See also [Creating a pull request from a fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork).

### Reviewing
* See [Checking out pull requests locally](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/checking-out-pull-requests-locally).

# [Miniconda](https://docs.conda.io/en/latest/miniconda.html)
We recommend using [__Miniconda__](https://docs.conda.io/en/latest/miniconda.html) (a lightweight version of [Anaconda](https://www.anaconda.com/products/individual)) to manage your Python environments and to install JupyterLab.
Anaconda is one of the most widely used package-management solutions for Python with 1,500+ popular packages out of the box, including the most common ones used in computational courses and research at UNLV.
Below are instructions and external resources for setting up Miniconda depending on your operating system.

## Windows
The first step is to get Linux running inside your Windows machine using the [__Windows Subsystem for Linux__ (__WSL__)](https://docs.microsoft.com/en-us/windows/wsl/about).
Follow the _first three_ (3) sections of the [Get started with the Windows Subsystem for Linux](https://docs.microsoft.com/en-us/learn/modules/get-started-with-windows-subsystem-for-linux/) guide (i.e., ["Introduction"](https://docs.microsoft.com/en-us/learn/modules/get-started-with-windows-subsystem-for-linux/1-introduction) through ["Integration between Windows and Linux file systems"](https://docs.microsoft.com/en-us/learn/modules/get-started-with-windows-subsystem-for-linux/3-integration-between-linux-and-windows)).
We recommend installing __Ubuntu__ as your Linux distribution, for easibility and widespread support.

With WSL installed and access to the terminal, install Miniconda as follows:
1. Open your WSL terminal (e.g., _Ubuntu_) and enter the following download command (copy with __`Ctrl+V`__ but paste by __right-clicking__, then press the __Enter__ or __Return__ key):
```bash
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
```
2. To install, run: 
```bash
bash Miniconda3-latest-Linux-x86_64.sh
```
3. Follow the prompts on the installer screens; if you are unsure about any setting, accept the default (you can change them later).
5. When the installer finishes, close then re-open your terminal window for the changes to take effect.
6. Test your installation: in the terminal, run the command `conda list`.
If installed correctly, a list of installed packages appears

_Source: [Installing on Linux — conda documentation](https://conda.io/projects/conda/en/latest/user-guide/install/linux.html)._

## macOS
See [Installing on macOS](https://docs.conda.io/projects/conda/en/latest/user-guide/install/macos.html).

## Linux
See [Installing on Linux](https://docs.conda.io/projects/conda/en/latest/user-guide/install/linux.html).


# [JupyterLab](https://jupyterlab.readthedocs.io/en/stable/)
If you do not already have Jupyter Notebook or JupyterLab installed, we recommend setting up [Miniconda](#Miniconda) first ([see above](#Miniconda)).
Below are resources and instructions for setting up JupyterLab on your local PC as well as usage guides and tutorials.

## Setup
1. Open your terminal.
2. Install JupyterLab with:
```bash
conda install -c conda-forge jupyterlab
```
3. [Start JupyterLab](https://jupyterlab.readthedocs.io/en/stable/getting_started/starting.html).

## Tutorials
- [The JupyterLab Interface](https://jupyterlab.readthedocs.io/en/stable/user/interface.html)
- [**YouTube**: How to Use JupyterLab (6:35)](https://youtu.be/A5YyoCKxEOU)
- [**YouTube**: Jupyter Lab Tutorial (21:42)](https://youtu.be/7wfPqAyYADY)


# [Python](https://www.python.org/)
Once everything's set up and working, you can open a new Jupyter notebook file (e.g., `Untitled.ipynb`) to begin writing and executing [Python](https://www.python.org/) code.
[Python](https://en.wikipedia.org/wiki/Python_(programming_language)) is a mature, interpreted high-level general-purpose programming language and consistently ranks as one of the most popular and easy to learn.
With hundreds of thousands of packages available at the [Python Package Index (PyPI)](https://pypi.org/) alone, there's no shortage of free learning resources available on the web, but we list a few:

## Additional resources
- "Learn the Basics" section at [Learn Python - Free Interactive Python Tutorial](https://www.learnpython.org/)
- [Installing Packages — Python Packaging User Guide](https://packaging.python.org/en/latest/tutorials/installing-packages/)
