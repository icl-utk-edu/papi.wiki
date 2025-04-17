* [Key Overview](https://github.com/icl-utk-edu/papi/wiki/PAPI-Overview)
* [How to Download and Install PAPI](Downloading-and-Installing-PAPI)
* [PAPI Programmer's Reference (Man Pages)](http://icl.cs.utk.edu/projectsdev/papi/docs/)
* [How to Use PAPI](Using-PAPI)
* [Counting Floating Point Operations on Intel Sandy Bridge, Ivy Bridge and Haswell](PAPI-Flops)
* [Supported Architectures](Supported-Architectures)
* [PAPI Releases](PAPI-Releases)
* [How to Report a PAPI Bug](PAPI-Bug-Report)
* [PAPI Papers and Presentations](https://www.icl.utk.edu/view/biblio/project/papi?items_per_page=All)

***

# Introduction

The Performance Application Programming Interface (PAPI) provides tool designers and application engineers with a consistent interface and methodology for the use of low-level performance counter hardware found across the entire compute system (i.e. CPUs, GPUs, on/off-chip memory, interconnects, I/O system, energy/power, etc.). PAPI enables users to see, in near real time, the relations between software performance and hardware events across the entire computer system.

[The ECP Exa-PAPI project](https://icl.utk.edu/exa-papi/) builds on the latest PAPI project and extends it with:

* Performance counter monitoring capabilities for new and advanced ECP hardware, and software technologies.
* Fine-grained power management support.
* Functionality for performance counter analysis at "task granularity" for task-based runtime systems.
* "Software-defined Events" that originate from the ECP software stack and are currently treated as black boxes (i.e., communication libraries, math libraries, task-based runtime systems, etc.)

The objective is to enable monitoring of both types of performance events---hardware- and software-related events---in a uniform way, through one consistent PAPI interface. Third-party tools and application developers will have to handle only a single hook to PAPI in order to access all hardware performance counters in a system, including the new software-defined events.


***


# Documentation

* [PAPI Wiki](https://github.com/icl-utk-edu/papi/wiki/) is the main documentation for HOWTOs, Supported Architectures, PAPI Releases.
* [PAPI Papers and Presentations](https://www.icl.utk.edu/view/biblio/project/papi?items_per_page=All)


***


# Getting Help

* Visit our FAQ at: <https://icl-utk-edu.github.io/papi/PAPI_FAQ.html> 
  or read a snapshot of the FAQ in papi/PAPI_FAQ.html
* For questions and assistance with PAPI, email ptools-perfapi@icl.utk.edu.
* For bug reports, create an issue [here](https://github.com/icl-utk-edu/papi/issues).
* You can also join the PAPI User Google group by going to
  <https://groups.google.com/a/icl.utk.edu/forum/#!forum/ptools-perfapi> 
  to read historical postings to the list.

***


# Contributing

The PAPI project welcomes contributions from new developers. Contributions can
be offered through the standard GitHub pull request model. We strongly
encourage you to coordinate large contributions with the PAPI development team
early in the process.

**For timely pull request reviews and feedback, it is important to submit 
one (1) pull request per feature / bug fix.**

In order to create a pull request on a public read-only repo, 
you will need to do the following:

1. Fork the PAPI repo (click "fork" in the upper right corner, give an optional repository name, and then select "Create fork").

2. Clone it.

3. Create a feature branch for every feature, no matter how small (from branch master `git checkout -b feature_branch`).

4. Make your changes and push them to remote (`git push -u origin feature_branch`).

5. Click "create pull request" from your PAPI fork (not the PAPI repo) in GitHub.

6. Optionally, rebase the feature branch onto PAPI master before merging (see below).

**Git merge model**

PAPI adopts the git merge model. This means that new features get integrated into the history through merge commits. A clean history would look something as follows:

```
*   185dcb38b Merge pull request #xxx from neo/rocm_feature_branch
|\
| * efdcf6512 rocm: add tests for introduced changes
| * 55ebf1416 rocm: make changes to rocm component
|/
*   b2b142317 Merge pull request #yyy from morpheus/cuda_feature_branch
|\
| * 2e7a0bbe4 cuda: add matrix multiplication test
|/
*   220b0f28e Merge pull request #zzz from trinity/libpfm4_udpate_branch
|\
| * 42df8d271 libpfm4: update to latest master
|/
*   2cac08381 Merge pull request #xyz ...
```

The above history is the result of rebasing feature branches onto PAPI master before merging. To rebase a feature branch onto PAPI master contributors can do the following:

1. Add a remote for PAPI master into their local: `git remote add upstream https://www.github.com/icl-utk-edu/papi.git`

2. From the local master branch do: `git fetch upstream master && git reset --hard FETCH_HEAD`

3. Switch to the feature branch and do: `git rebase master`

4. Optionally, if conflicts are detected during rebase, resolve them, add changes to the staging area and continue rebasing: `git add -u && git rebase --continue`

5. Finally, push the rebased feature branch to the remote: `git push -f origin feature_branch`

**Authors PR Checklist**

PRs, and code within them, should follow a certain format, made available to the users through a checklist. A checklist example can be seen below:

<img width="850" alt="image" src="https://github.com/icl-utk-edu/papi/assets/851634/2913b4b7-e1e8-4a8f-8434-38874fdc7515">

The same list will be available to newly opened PRs.
***

# Resources

* Visit the [Exa-PAPI website](https://icl.utk.edu/exa-papi/) to find out more
  about ongoing PAPI and
  [PAPI++](https://www.exascaleproject.org/papi-as-de-facto-standard-interface-for-performance-event-monitoring-at-the-exascale/)
  developments and research.
* Visit the [PAPI website (retired)](https://icl.utk.edu/papi/) for basic
  information about PAPI.
* Visit the [ECP website](https://www.exascaleproject.org/) to find out more
  about the DOE Exascale Computing Initiative.

***


# License

    Copyright (c) 2023, University of Tennessee
    All rights reserved.

    Redistribution and use in source and binary forms, with or without
    modification, are permitted provided that the following conditions are met:
        * Redistributions of source code must retain the above copyright
          notice, this list of conditions and the following disclaimer.
        * Redistributions in binary form must reproduce the above copyright
          notice, this list of conditions and the following disclaimer in the
          documentation and/or other materials provided with the distribution.
        * Neither the name of the University of Tennessee nor the
          names of its contributors may be used to endorse or promote products
          derived from this software without specific prior written permission.

    THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
    ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
    WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
    DISCLAIMED. IN NO EVENT SHALL UNIVERSITY OF TENNESSEE BE LIABLE FOR ANY
    DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES
    (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES;
    LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND
    ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
    (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS
    SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
