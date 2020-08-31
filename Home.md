# Project: SPDX Plugins for package managers
## Author: Ekong Obie Philip
## Mentors: Philippe Ombredanne, Kate Stewart, Santiago Torres-Arias

## Links to work done:
* https://github.com/ekongobie/spdx-py-build-tool
* https://github.com/ekongobie/spdx-npm-build-tool

## Project abstract:
Nowadays, there are numerous ways to generate an spdx document for a given package. My last project focused on one way, using SPDXIDs. My previous project, like many others, required some configuration from the user, and little automation. 
What if some users are not technical enough to perform those setup tasks to then generate an spdx document? 
The information used by package managers could be reused to generate SPDX documents. SPDX produces a standard Bill of Materials for software containing package and license information.
Could there be a way to seamlessly generate spdx documents in packages via their package managers?

# Project importance:
This project is important because it will improve the efficiency and adoption of spdx, as people will be able to generate spdx documents with little or no configuration.

# Workplan:
The project was to create spdx build tools for the most prominent package managers to ease their adoption in the spdx community and beyond.
I identified the following as priority package managers to be implemented:
- Python / PIP
- JavaScript / NPM
- Ruby / Gems
- Rust / Cargo
Even though this seemed to be too big a task for a member of the spdx community, For me, it was the opportunity to work intensely with mentors and see how fast I could go.

I started out by working on the Python/PIP plugin, whose design was changed a lot in the first month of the project. After completion of the the python plugin, I tested it manually, hosted it on Pypi, tested one more time, before proclaiming it as complete. This was the most important plugin as the code had to be reused for subsequent plugins.

Then I worked on the Javascript plugin, hosted it on the npm repo and tested manually.

Currently, given my little experience in Ruby, I am working on the Ruby gem, by reusing the code of the Python plugin.


## Study project prerequisites and tools:
The python plugin includes the following:
"checksumdir==1.2.0",
"isodate==0.6.0",
"pip==9.0.1",
"pkg-resources==0.0.0",
"ply==3.11",
"pyparsing==2.4.7",
"rdflib==5.0.0",
"setuptools==39.0.1",
"six==1.15.0",
"spdx-tools",
"pytest",

## Create a basic command-line python project:
I created a python project, and pushed it on github. This project did the following:
* took project folder to scan as parameter
* Got the installed dependencies of the project(no extra request to install dependencies)
* Got all files in each of the folders concerned(project folder and dependencies folders)
* Get spdx identifiers in the folders
* Use Python tools to generate an spdx tag-value document from the identifiers
* Write tests for the above tasks
* Host the project on PyPi
* Manually install and test the spdx file creation from the hosted repo on PyPi

### Environment:
Inorder to guarantee that the tool functions properly nor matter the environment, this tool is hosted on pypi and therefore installable on most operating systems, for use with python projects.
So, wherever you are developing python a python project and are using pip to install dependencies, you can use this tool without any quacks.

### Usage:
It is best practice to develop python project in a virtualenv. This was taken into account during the development of this tool; however, it is not a prerequisite. If you are not in a virtualenv, the generated spdx document might be messy.
So, please use a virtualenv.
Activate the virtualenv.
Install the tool, using pip: `pip install --`
Inorder to generate the spdx document for a given project, run `spdx-build project_path  spdx_file_name --tv`
The spdx document will be generated and included in the project_path
Given the simplicity of the above, doing the same in any continuous integration tool is easy.

##  Create a basic command-line npm project:
* Create basic npm package
* Install python-shell to call on the python code above with parameters from the command line
* Link up the project with the python code via Python-shell
* Test manually
* Host project on npm

### Usage:

#### Via github clone
- Clone this repo,
- From your command line , navigate to this project directory
- Once in this project directory, execute the following:
Say you want to scan the folder located at '~/Desktop/tests/bitbake/'
and want the generated spdx file to be named spdxfilename
Run:
`spdx-npm-build-tool '~/Desktop/tests/bitbake/' spdxfilename --tv`

Check in the folder ~/Desktop/tests/bitbake/, you have your generated spdx file with name spdxfilename.spdx

## Skip files:
Using python glob, I added the functionality to be able to skip files during scan, using patterns from glob. These patterns can be specified in the command that scans a repo.


# Final notes:
This was a challenging and interesting project. I did much research, meetings, and improved as a software developer. I look forward to this experience as long as I can. However, I will keep contributing to spdx and I look forward to that.


