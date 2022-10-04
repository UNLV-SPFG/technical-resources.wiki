# [Jupyter](https://jupyter.org/)
For installation, see the [**JupyterLab**](https://github.com/UNLV-SPFG/technical-resources/wiki/Getting-Started#jupyterlab) section on our [Getting Started](https://github.com/UNLV-SPFG/technical-resources/wiki/Getting-Started) page.

## [Kernels](https://docs.jupyter.org/en/latest/projects/kernels.html#kernels-langs)
"Kernels are programming language specific processes that run independently and interact with the Jupyter Applications and their user interfaces. [ipykernel](https://github.com/ipython/ipykernel) is the reference Jupyter kernel built on top of [IPython](https://ipython.org/), providing a powerful environment for interactive computing in Python" ([source](https://docs.jupyter.org/en/latest/projects/kernels.html#kernels)).

See links below to install additional versions of Python or other languages like [Julia](https://julialang.org/) or [R](https://www.r-project.org/):
* [Installing the IPython kernel](https://ipython.readthedocs.io/en/latest/install/kernel_install.html)
* [Jupyter kernels](https://github.com/jupyter/jupyter/wiki/Jupyter-kernels) (e.g., Julia, R)


# [Miniconda](https://docs.conda.io/en/latest/miniconda.html)
For installation, see the [**Miniconda**](https://github.com/UNLV-SPFG/technical-resources/wiki/Getting-Started#miniconda) section on our [Getting Started](https://github.com/UNLV-SPFG/technical-resources/wiki/Getting-Started) page.

## [Conda environments](https://docs.conda.io/projects/conda/en/latest/user-guide/concepts/environments.html?highlight=virtual%20environments#virtual-environments)
By keeping them separate and individually activatable (terminal) or accessible (via kernels in Jupyter), you can tailor conda environments to contain only necessary packages for a particular project and upgrade Python or a package without breaking any working environments for another project.



# [The NAS Supercomputer Cluster](https://www.nas.nasa.gov/hecc/)

NASA's High End Computing Capability (HECC) Computing Environment encompasses several different supercomputing clusters, including the Pleiades, Aitken, Endeavour, and Electra supercomputers.  Our group has access to the Pleiades supercomputer, so it is helpful to know some of the basic commands used around the system.

Detailed information about the HECC system can be found at the [HECC Website](https://www.nas.nasa.gov/hecc/) or at the [HECC Knowledge Base](https://www.nas.nasa.gov/hecc/support/kb/).  Important information about the basic structure of HECC, the workflow of job submissions, and troubleshooting account details is outlined below.

### System Overview



### Job Submission and Tracking

HECC Uses the Portable Batch System (PBS) for job submissions. There are several different [job queues](https://www.nas.nasa.gov/hecc/support/kb/pbs-job-queue-structure_187.html) that are used for job submissions.  

The major types of queues used on HECC are:
* **devel** - 1 job, 2 hrs max
* **debug** - 2 jobs, 2 hrs max
* **normal** - unlimited jobs, 8 hrs max
* **long** - unlimited jobs, 5 days max
* **low** - unlimited jobs, 4 hrs max

To specify which job queue to use, as well as the number of cores/processors to be used for the job, you can add a header in the PBS input file:

`# PBS -q normal`

Jobs are submitted using the `qsub` command and the .pbs file `job_file`:

`qsub <job_file>`

The status of current jobs can be checked using `qstat`, for example:

`qstat -u <username>`

shows all jobs currently running under your username.

### Account Management
The HECC system has some [Job Accounting Utilities](https://www.nas.nasa.gov/hecc/support/kb/job-accounting-utilities_172.html) that can be used to check how much of your computing resources have been used up.  While connected to the system, use the `acct_ytd` or `acct_query` commands:

```acct_ytd```

```acct_query -b dd/mm/yyyy -e dd/mm/yyyy```

`acct_ytd` lists the year-to-date usage for any GID resources available to you, while `acct_query` lists detailed information about resource usage (how many resources went towareds each queue, for example).  The beginning and end dates to be searched can be specified.


Each user has a limit to the amount of data they are able to store on the system, known as a quota.  To check your quota usage on the Pleiades filesystems, use

`quota -v`

The /nobackup filesystems have a different amount of storage available.  To see how much data you are currently using here, use the command

`lfs quota -hu <username> /nobackup/<username>`

replacing `<username>` with your username.

For long-term storage of files, NAS recommends moving your files to the Lou system instead.
