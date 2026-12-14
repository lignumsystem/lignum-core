# The LIGNUM System
At the heart of the LIGNUM system is *lignum-core*. It currently consists of seven projects, 
providing the foundational libraries and binaries necessary to build LIGNUM applications.

```
lignum-core
├── Firmament:      Standard overcast sky (SOC) 
├── LEngine:        Lindenmayer system 
├── XMLTree:        LIGNUM tree XML representation 
├── c++adt:         General purpose classes
├── qt-workbench:   LignumWb application for tree visualization
├── stl-lignum:     LIGNUM tree and generic algorithms
└── stl-voxelspace: Voxel space

7 directories
```
macOS 27 Golden Gate marks the final stop for Intel apps. As a result, qt-workbench and its `LignumWb` 
application will be removed; they rely on Qt4, which does not support Apple silicon. `LignumWb` has been
superseded by LignumVTK.

## Operating system requirements
The LIGNUM system is developed for macOS, with Ubuntu Linux used to verify software portability.

## Install required software
The LIGNUM system and its applications require third-party software, which is freely available
from the respective developer websites or software package managers. The command-line examples are
for macOS and the package manager is [MacPorts](https://www.macports.org). 

### Xcode
Xcode is the integrated development environment (IDE) for macOS
and provides C++ toolchain. Download and install Xcode from App Store. 
Install also command line tools:

	sudo xcode-select --install

Xcode is a mandatory dependency for the MacPorts system.

### MacPorts
Install MacPorts from [MacPorts](https://www.macports.org) website. Once installed
use the `port` command line interface in Terminal for package management.

To find available ports matching a keyword, use *search*:

	port search python
	port search --name --line --regex '^python[a-zA-Z0-9]*$'
	
By default, `port search` scans both port names and descriptions (which merely mention *python*),
often returning a lot of unrelated information. The latter example serves as a useful, reusable
template to list all supported (Python) ports[^port]. The flags are:

+ *--name*: Limit the search strictly to port names.
+ *--line*: Format the output to a single line for each matching port.
+ *--regex*: Interpret the search term as a regular expression.
   
The regular expression reads: *from the beginning of the line (^), the word *python* followed by zero or more
alphanumeric characters ([a-zA-Z0-9]\*) until the end of line ($)*.
	 
Query *notes* or *info* for quick package details, for example:

	port notes python314
	port info python314

Each major macOS release requires new macOS-specific MacPorts version and updated packages.
Fortunately, existing installed ports remain functional and usable during this transition,
allowing this migration to be made at a more convenient or appropriate time. Delaying major update
allows time for package compatibility updates.

To remove all installed packages and compilation work:

	sudo port -fp uninstall installed
	sudo port reclaim
	
This leaves only the MacPorts installation and configuration on the system.

To strip MacPorts package manger from your system completely, delete the MacPorts system user and group
and remove its core directories via the Terminal. Optionally, clean up `/opt/local/bin` and `/opt/local/sbin`
from the PATH in your shell profile. For command-line details and unusual or non-standard setups, consult the official
[MacPorts Uninstallation Guide](https://guide.macports.org/chunked/installing.macports.uninstalling.html).

### CMake
Use CMake to manage the configuration and build process for lignum-core and 
its associated LIGNUM applications. In MacPorts, CMake is available in 
two main versions:

	sudo port install cmake       #CMake 3.x
	sudo port install cmake-devel #CMake 4.x

`cmake` is the stable release version and `cmake-devel` tracks the latest features and changes.
These packages are mutually exclusive; you can only install one.

### HDF5
[HDF5](https://www.hdfgroup.org) files act like a file system within a single file,
using a hierarchical structure to store large self-documenting datasets. This standardized
storage format is used to save simulation configuration and results, including the
simulated trees:

	sudo port install hdf5
	
HDF5 facilitates seamless data analysis for high-level languages like R or Python. 
Both offer dedicated packages — `rhdf5` and `h5py`, respectively — that implement the 
HDF5 API for reading, writing, and inspecting data.

See *hdf5* port notes when accessing network mounted file systems.

### Qt Toolkit
Simulated trees are saved and read in XML format implemented with the [Qt XML module](https://doc.qt.io/qt-6/qtxml-index.html),
ensuring compatibility with both Qt5 and Qt6. The Qt XML module module is part of the foundational ports
`qt5-qtbase` and `qt6-qtbase`:

	sudo port install qt5-qtbase #Qt5 version
	sudo port install qt6-qtbase #Qt6 version

MacPorts allows both Qt5 and Qt6 to co-exists.

Optionally, both Qt5 and Qt6 have *meta-ports* that will trigger the installation of the whole
Qt library system. The Qt5 installation is straightforward:

	sudo port install qt5 #Qt5 libraries and headers
	
Qt6 installation is more complex because the `qt6-qtwebengine` uses Metal toolchain,
which is no longer bundled with Xcode 26. First, install Metal:

	sudo port selfupdate
	sudo xcodebuild -downloadComponent MetalToolchain
	sudo xcodebuild -showComponent MetalToolchain
	sudo rm -f "$(sudo --user=macports getconf DARWIN_USER_TEMP_DIR)/xcrun_db"

To install Qt6:

	sudo port install qt6 #Qt6 libraries and headers

If Qt6 installation fails, try restarting Mac; this clears the `xcrun` cache in Xcode, 
which may resolve the issue (see [Metal toolchain](https://trac.macports.org/wiki/TahoeProblems#MetaltoolchainisnolongerbundledinXcode)).

### LignumVTK and VTK
LignumVTK now replaces `LignumWb` for visualization. The [VTK](https://vtk.org) Visualization Toolkit converts 
LIGNUM trees and voxel space data into VTK files for final visualization in [ParaView](https://www.paraview.org).
To install VTK:

	sudo port install vtk

### ParaView
ParaView is the open source post-processing visualization software. 
Install from [ParaView](https://www.paraview.org) home page.

> [!IMPORTANT]
> Choose the right processor architecture for macOS: Intel or Apple Silicon.

### Doxygen and LaTeX
Documentation of the *lignum-core* and the LIGNUM system applications is generated
with Doxygen comment blocks in the software. LaTeX is used to typeset mathematical equations
and notations with standard LaTeX formula commands. Auxiliary packages such as *amsmath*
or *amstex* are not used.

To install necessary ports:

	sudo port install doxygen +qt5     #doxygen with Qt5 dependency
	sudo port install doxygen-launcher #doxygen and doxywizard GUI
	sudo port install graphviz         #Graphviz and dot for Doxygen figures
	sudo port install texlive [+full]  #LaTeX [full] installation 

The `doxygen` port provides the stable version, whereas the `doxygen-devel` package
tracks the latest Doxygen development releases. 

Use `doxywizard` to edit Doxygen configuration files called *Doxyfiles*. Each project specifies
its settings - including the software configuration - in its own *Doxyfile*. By convention
in the LIGNUM system applications, set *DoxygenDoc* as the destination directory for generated documentation.

To produce Doxygen software documentation:

	doxygen Doxyfile 2> errors.txt
	open  DoxygenDoc/html/index.html   #Final documentation

>[!TIP]
>MathJax renders mathematical equations in modern web browsers without requiring users to install specific fonts or software.

In *Doxyfile*, setting USE_MATHJAX = YES and configuring MATHJAX_FORMAT for *chtml* (HTML output, MathJax 4)
results in sharp, scalable, and interactive equations without needing local LaTeX build tools for static images.
By default, web browsers load MathJax on demand from a public [CDN](https://en.wikipedia.org/wiki/Content_delivery_network),
which requires an active internet connection[^jax].

#### LaTeX for the LIGNUM system and academic journals
The default MacPorts `texlive` package installation is sufficient for the LIGNUM system and writing
academic journal articles. Upgrading to the *+full* variant consumes an additional 8+ GB of disk space
for packages rarely needed. Furthermore, the *+full* variant introduces a complex dependency tree that can force
hours of local source file compilation. These builds are  prone to errors, particularly following
the launch of a major macOS version when package compatibility is still being updated.

The *endfloat* and *caption* packages provide the flexibility to position tables and figures anywhere
within a manuscript, typically at the very end:

	sudo port install texlive-latex-extra
	
BibTeX is the original bibliography management system, and historically allows only for the ASCII 
character set. The modern alternative is the UTF-8 native BibLaTeX with Biber:

	sudo port install texlive-bibtex-extra
	sudo port install biblatex-biber
	biber -v  #Command line check 

Journals that accept LaTeX manuscripts define the specific preambles — whether proprietary or
built-in — and bibliography style files required for submission.

### Python
Some C++ projects use Cython to expose their software as Python packages. 
To set up Python environment: 

+ Install Python
+ Create a Python virtual environment
+ Install Cython 
+ Install the required packages

Follow the Terminal command line sequence:

	sudo port install python312                               #Python 3.12
	/opt/local/bin/python3.12 -m venv ~/venv/lignumsystem     #Create a Python virtual environment
	source ~/venv/lignumsystem/bin/activate                   #Activate the virtual environment
	(lignumsystem) pip install --upgrade pip setuptools wheel #Core packaging tools for Python 3.12
	(lignumsystem) pip install Cython                         #Cython for Python 3.12
	(lignumsystem) pip install -r requirements.txt            #Install the required python packages

The [requirements.txt](https://github.com/lignumsystem/lignum-core/blob/master/requirements.txt) 
file is available in the *lignum-core* directory.

The build processes for C++ extensions with Cython are in *setup.py* files:
	
	(lignumsystem) python3 setup.py build_ext --inplace
	
See detailed instructions for each use case.

> [!TIP]
> In the example the *lignumsystem* virtual environment is in the *~/venv* directory, where
> the tilde (~) denotes home directory. Centralizing environments this way makes them 
> easier to locate and manage.

### MacPorts: port installation issues

#### Cannot activate openldap
Since `openldap` is needed only  as a library dependency for `gnupg2` (meaning you do not need to run an LDAP server daemon),
configure MacPorts not to install */Library/LaunchDaemons* symbolic links. Then rebuild the `openldap` package from source
to exclude `/Library/LaunchDaemons/org.macports.slapd.plist`.

First, add the `startupitem_install no` directive to `/opt/local/etc/macports/macports.conf`:

	echo "startupitem_install no" | sudo tee -a /opt/local/etc/macports/macports.conf

Then, remove the old `openldap` archive and reinstall it from source:

	sudo port clean --all openldap
	sudo port -f uninstall openldap
	sudo port -s install  --unrequested openldap  #Install from source as a dependency

On recent macOS versions — such as Sequoia, Tahoe, and Golden Gate — Apple tightened security
around */Library/LaunchDaemons/*. These changes include stricter background item management and
tighter ownership rules for symbolic links in the system API `clonefile` function. Consequently,
if MacPorts calls `clonefile` to extract symbolic links into */Library/LaunchDaemons/* — or if
that destination directory contains restrictive ACL flags or pre-existing files — macOS returns an EPERM
("Operation not permitted") error.

#### Failed to build qt5-qtwebengine: command execution failed
This error can occur because of an incompatibility between modern Apple Clang compilers
and older Chromium source code embedded inside qt5-qtwebengine. Use an older `clang-17`
bundled with MacPorts. 

	sudo port install clang-17
	sudo port clean qt5-qtwebengine
	sudo port install qt5-qtwebengine

#### Error: Failed to destroot qt6-qtwebengine: xinstall:
This error occurs because MacPorts' staging system (`xinstall`) attempts to copy compiled files into
the destination directory (destroot) before the required nested folder path for QtWebEngineCore.framework
resources has been created. MacPorts does not generate this directory structure automatically.

Solution: create the necessary folder path in the error message manually, for example:

	sudo mkdir -p /opt/local/var/macports/build/qt6-qtwebengine-e1fa6a31/work/destroot/opt/local/libexec/qt6/lib/QtWebEngineCore.framework/Resources/
	
#### jxrlib installation fails
LaTeX installation or ugrade can fail because the CMake configuration for `jxrlib` is
incompatible with CMake 4. Temporarily downgrade to CMake 3 and reinstall `texlive`:

	sudo port uninstall cmake-devel #CMake 4
	sudo port install cmake         #CMake 3
	sudo port install texlive       #Alternatively: sudo port upgrade texlive
	
Finally, replace CMake 3 with CMake 4. 

#### doxygen +qt5 variant installation fails
The installation of *doxygen* and *doxygen-devel* ports may fail with *+qt5* variant
due to configuration issues in the Portfile. Temporarily hide */opt/local/include/iconv.h*
(MacPorts version) during the build:

	sudo mv /opt/local/include/iconv.h /opt/local/include/iconv.h.bak
	sudo port install doxygen-devel +qt5
	sudo mv /opt/local/include/iconv.h.bak /opt/local/include/iconv.h

This allows the compiler include the system *iconv.h* and link to the compatible
macOS 27 SDK's *libiconv* library.

### R and RStudio
`R` is used in data analysis in the LIGNUM system. Download `R` from [CRAN](https://cran.r-project.org).
`RStudio` is a popular choice to replace the built-in `R GUI`. Download `RStudio` from 
[Posit](https://posit.co/products/open-source/rstudio/).

[tidyverse](https://www.tidyverse.org) is a collection of `R` libraries 
for data science:
	
	install.packages("tidyverse") #Function call in the R console

### Emacs
Emacs is a popular text editor in software engineering. Download and install
from the [official web site](https://www.gnu.org/software/emacs/).

## Building the LIGNUM system applications
The lignum-core project and its applications are built using the [CMake](https://cmake.org) 
build system. The CMake build process consists of four phases:

+ Create a build directory: This keeps the source tree clean.
+ Generate the build system: CMake inspects the CMakeLists.txt files.
+ Compile the project: Create binaries and libraries.
+ Install the project: Copy binaries and libraries to install locations.

CMake offers hundreds of built-in variables and functions while supporting custom definitions 
for complete build system tailoring. It also integrates popular software packages, making it easy
to incorporate external dependencies.

> [!TIP]
> [The CMake tutorial](https://cmake.org/cmake/help/latest/guide/tutorial/index.html) 
> is an excellent starting point, while the CMakeLists.txt files within LIGNUM
> provide practical, system-specific examples.

### CMake example for lignum-core
To build lignum-core using Unix Makefiles, follow these steps:

	git clone https://github.com/lignumsystem/lignum-core.git #Download the software
	cd lignum-core
	mkdir release                       #Build directory 
	cd release
	cmake .. -DCMAKE_BUILD_TYPE=Release #Makefile release build system.
	make                                #Compile
	make install                        #Install software components

The *Release* build system results optimized, production-ready code. 
To debug, switch to the *Debug* build configuration in Makefile system 
or generate Xcode project:

	cmake .. -DCMAKE_BUILD_TYPE=Debug #Makefile debug build system
	cmake .. -G Xcode                 #Xcode build system

The `make clean` command in the Makefile system clears the build environment 
to ensure all changes are captured during recompilation. To reset the build
system, simply remove the build directory and recreate it.

> [!NOTE]
> Each CMake build directory is limited to one build configuration. This means that
> different build configurations must be in separate build directories.
> Choose descriptive names like *release*, *debug* or *xcode* for these directories.

### Setting up a new project
Setting up a LIGNUM project involves both lignum-core and the new project. 
For instance, the LignumForest development environment uses the following top-level 
directory structure:

```
lignum-core/
├── CMakeLists.txt
├── Firmament
├── Graphics
├── LEngine
├── LignumForest
│   └── CMakeLists.txt
├── Pine
├── XMLTree
├── c++adt
├── qt-workbench
├── stl-lignum
└── stl-voxelspace
10 directories, 2 files
```
The root CMakeLists.txt for LignumForest specifies lignum-core as a build-time dependency.

The [PROGRAMMING_GUIDELINES](PROGRAMMING_GUIDELINES.md) outline recommended practices for LIGNUM application development.

## Litterature to cite the LIGNUM model

### Core model
To refer to the LIGNUM model in general:

Perttunen *et al.* (1996), *Annals of Botany*, https://doi.org/10.1006/anbo.1996.0011

### Applictions
Choose the relevant publication, for example:

Perttunen *et al.* (2001), *Annals of Botany*, https://doi.org/10.1006/anbo.2001.1489<br>
Sievänen *et al.* (2008), *Functional Plant Biology*, https://doi.org/10.1071/FP08077<br>
[^port]: MacPorts maintains software projects as distinct *ports*, and a specific release of a port is a *port version*.
	For example, each major Python release has its own port (such as `python314`), with increasing version and revision
	numbers over time due to ongoing maintenance.
[^jax]: MathJax can be hosted locally.






