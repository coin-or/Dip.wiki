
 DIP (*D*ecomposition for *I*nteger *P*rogramming) is an open-source extensible software framework for implementing decomposition-based bounding algorithms for use in solving large-scale discrete optimization problems. The framework provides a simple API for experimenting with various decomposition-based algorithms, such as Dantzig-Wolfe decomposition, Lagrangian relaxation, and various cutting plane methods. Given a compact formulation and a relaxation, the framework takes care of all algorithmic details associated with implementing any of a wide range of decomposition-based algorithms, such as branch and cut, branch and price, branch and cut and price, subgradient-based Lagrangian relaxation, branch and relax and cut, and decompose and cut. The user can specify customizations, such as methods for generating valid inequalities and branching, in terms of the variables of the compact formulation, without having to worry about the details of any required reformulations. DIP is used in combination with [CHiPPS](https://projects.coin-or.org/CHiPPS), which provides the underlying tree search methodology. 

DIP does not currently have extensive documentation, but the design and implementation of DIP are described in more detail in Chapter 4 of the doctoral dissertation of Matthew Galati (linked below) and the thoery behind DIP is described in both of the following below links.
 *  M. Galati, [Decomposition in Integer Linear Programming](http://coral.ie.lehigh.edu/~ted/files/papers/MatthewGalatiDissertation09.pdf), Doctoral Dissertation, Lehigh University, December 2009.
 * T.K. Ralphs and M. Galati, [Decomposition in Integer Programming](http://coral.ie.lehigh.edu/~ted/files/papers/DECOMP04.pdf), in [Integer Programming: Theory and Practice](http://www.crcpress.com/shopping_cart/products/product_detail.asp?sku=1914&parent_id=&pc=), John Karlof, ed. (2005), 57-110.
Furthermore, the basic theory and various aspects of how DIP works are covered in the following presentations:
 * [Decomposition in Integer Linear Programming](http://coral.ie.lehigh.edu/~ted/files/talks/DECOMP-ICS13.pdf) (Full tutorial covering many aspects of decomposition-based methods)
 * [Overview of Decomposition and the DIP Software Framework](http://coral.ie.lehigh.edu/~ted/files/talks/DecompCSIRO11.pdf)
 * [Dip and DipPy: A Decomposition-based Modeling System and Solver](http://coral.ie.lehigh.edu/~ted/files/talks/DECOMP-INFORMS13.pdf)
 * [Generic Decomposition-based Solution Methods](http://coral.ie.lehigh.edu/~ted/files/talks/DecompISMP12.pdf)
 * [Automatic Methods for Finding Decompositions](http://coral.ie.lehigh.edu/~ted/files/talks/DecompCPAIOR13.pdf)
 * [DIP with CHIPPS: Decomposition Methods in Integer Programming](http://coral.ie.lehigh.edu/~ted/files/talks/DecompMichigan11.pdf)

DIP can be customized and called from the python-based modeling language [PuLP](https://projects.coin-or.org/PuLP) through the extension called [DipPy](https://projects.coin-or.org/Dip/wiki/DipPy).

For more information on supported platforms, links to dependent projects, current version, and more, click [here](http://www.coin-or.org/projects/Dip.xml)

_Note that the DIP project was formerly known as *DECOMP*._


## Latest Release

 * The latest stable version of DIP is ![](htdocs:Dip-latest-stable.png).
 * The latest release version of DIP is ![](htdocs:Dip-latest-release.png).
 * Click [here](https://projects.coin-or.org/Dip/log/) to see the current change log.


## Testing Status

Travis-CI (OS X and Linux) 


![](https://travis-ci.org/coin-or/Dip.svg?branch=master, link=https://travis-ci.org/coin-or/Dip) 

Appveyor (Windows) 


![](https://ci.appveyor.com/api/projects/status/omb0lhiutlh6qnco/branch/master?svg=true, link=https://ci.appveyor.com/project/tkralphs/dip) 



## Download

![](https://api.bintray.com/packages/coin-or/download/Dip/images/download.svg?version=0.92, link=https://bintray.com/coin-or/download/Dip/0.92/link) 



## Cite

![](https://zenodo.org/badge/23778922.svg, link=https://zenodo.org/badge/latestdoi/23778922)


## Supported Platforms

 * DIP has been built and tested on all popular platforms. 
    * GNU/Linux (gcc)
    * Microsoft Windows
      * CYGWIN (w/ either MINGW or SYGWIN gcc).
      * Visual C++ Version 9-11 (and probably more recent version also).
    * OS X
      * clang
      * gcc (Homebrew version tested)
 * DIP is most easily used through the Python-based modeling language DipPy, which has also been built and tested on all major platforms.
 * DipPy can also be used on Windows directly from Excel using the [Solver Studio](http://solverstudio.org) plug-in. Below are some screen shots that show DipPy being used in Solver Studio. 


## Screen Shots

| ![](SolverStudioPic1.PNG, 500px) | ![](SolverStudioPic3.png, 500px) |
|----------------------------------|----------------------------------|
| | |
|=  *Solver Studio screen shot*  =|=  *Choosing algorithm in Solver Studio*  =|
| | |
| ![](GrUMPyPic.PNG, 500px) | ![](DipPyPic2.PNG, 500px) |
| | |
|=  *Displaying search tree using GrUMPy*  =|=  *Editing DipPy Model with Eclipse and PyDev*  =|
| | |


## Download and Install

'''Binaries can be obtained 
 * Pre-compiled binaries are available on [BinTray](http://bintray.com/coin-or/download/Dip) and as part of the [COIN-OR Optimization Suite](https://www.coin-or.org/download/binary/OptimizationSuite/).
 * On Windows, the GUI installer for the COIN-OR Optimization Suite is [here](http://www.coin-or.org/download/binary/CoinAll/COIN-OR-1.7.4-win32-msvc10.exe).
 * DipPy can be installed on some platforms with `easy_install coinor.dippy`, installed on Windows alongside GiMPy [https://github.com/coin-or/GiMPy] using an install script, or easily built from source (see [here](https://projects.coin-or.org/Dip/wiki/DipPy)).

*Source code* can be obtained either by

 * Downloading a snapshot of the source code from the [DIP source code download page](http://www.coin-or.org/download/source/Dip), or
 * Checking out the latest stable source using a subversion client.
 * Checking out the code from [Github](https://github.com/coin-or/Dip)

The recommended method is to use subversion because it makes it easier to obtain updates. Below are some quick start guides for building on common platforms.

*Quick Start Guide for Unix-like Environments*

In a Unix-like environment (such as Linux or CYGWIN), the following commands may be used to obtain and build DIP from source using either SVN or git in most cases. For SVN, do
```
svn checkout https://projects.coin-or.org/svn/Dip/releases/0.92 Dip-0.92
cd Dip-0.92
```
For git do 
```
git clone --branch=stable/0.92 https://github.com/coin-or/Dip Dip-0.92
cd Dip-0.92
git clone --branch=stable/0.8 https://github.com/coin-or-tools/BuildTools/
BuildTools/get.dependencies.sh fetch
```
Finally, do
```
./configure
make
make install
```
Optionally, once could also execute `make test` to run DIP's unit test. 

*Quick Start Guide for Microsoft Visual C++ Users*

DIP Binaries can be obtained using the installer for the COIN Optimization Suite, which can be found [here](http://www.coin-or.org/download/binary/CoinAll) (look for the files ending in `.exe`. 

For Microsoft Visual C++ users, there are project files for MSVC++ Versions 9 and 10 available in the MSVisualStudio directory. First, obtain the source code using either a Windows subversion client (see the [COIN-OR FAQ](http://www.coin-or.org/faqs.html)) or download a snapshot. Open the solution file and build the `Decomp project`. The code should build out of the box with default settings. 

Note that one can also build in Windows using the cl compiler with the GNU autotools in either CYGWIN or MSys2. This provides an automated command-line build and more flexibility in specifying configuration options. To use this method, follow the instructions above but add `--enable-msvc=MD` as an argument to the `configure` command.


## News

January 15, 2017
 * DIP [0.92.3](https://projects.coin-or.org/Dip/browser/releases/0.92.3) released.
    * Update dependencies
    * Minor bug fix
    * Add support for Appveyor and Travis
    * Install examples with DipPy
    * Click [https://projects.coin-or.org/Dip/changeset?old_path=%2Freleases%2F0.92.2&new_path=%2Freleases%2F0.92.2 here] to view change set for this release.

November 12, 2015

 * DIP [0.92.2](https://projects.coin-or.org/Dip/browser/releases/0.92.2) released.
    * Got rid of pesky global variable !DecompInf, fixing problem with static builds. 
    * Fix bugs in wedding planner example
    * Fix bugs in !DipPy to allow returning no solutions, even when an exact subproblem solver is used and to allow no branching candidates when branching. 
    * Click [https://projects.coin-or.org/Dip/changeset?old_path=%2Freleases%2F0.92.1&new_path=%2Freleases%2F0.92.2 here] to view change set for this release.

November 12, 2015

 * DIP [0.91.6](https://projects.coin-or.org/Dip/browser/releases/0.91.6) released.
    * Fix bugs in wedding planner example
    * Fix bugs in !DipPy to allow no branching candidates when branching. 
    * Click [https://projects.coin-or.org/Dip/changeset?old_path=%2Freleases%2F0.92.2&new_path=%2Freleases%2F0.92.2 here] to view change set for this release.

October 8, 2015

 * DIP [0.92.1](https://projects.coin-or.org/Dip/browser/releases/0.92.1) released.
    * Fixed problem with dependency linking
    * Click [https://projects.coin-or.org/Dip/changeset?old_path=%2Freleases%2F0.92.1&new_path=%2Freleases%2F0.92.0 here] to view change set for this release.

October 1, 2015

 * DIP [0.92.0](https://projects.coin-or.org/Dip/browser/releases/0.92.0) released.
    * First release in stable series (see new features below).
    * Click [https://projects.coin-or.org/Dip/changeset?old_path=%2Freleases%2F0.92.0&new_path=%2Freleases%2F0.91.5 here] to view change set for this release.

September 26, 2015

 * DIP [0.91.5](https://projects.coin-or.org/Dip/browser/releases/0.91.5) released.
    * Small bug fix when SYMPHONY is used and multiple columns are generated in each iteration.
    * Click [https://projects.coin-or.org/Dip/changeset?old_path=%2Freleases%2F0.91.5&new_path=%2Freleases%2F0.91.4 here] to view change set for this release.

September 22, 2015

 * DIP new stable version [0.92](https://projects.coin-or.org/Dip/browser/stable/0.92) released.
    * Substantially re-designed internals
    * Re-named some classes, functions, and parameters more intuitively.
    * Eliminated unnecessary "MILP" parameter section and joined it to "DECOMP", as well as making "DECOMP" the default parameter section name.
    * Changed parameter setting mechanism to make it possible to pass parameters directly to solvers using native parameters names.
    * Added interface to Gurobi.
    * Added ability to select solver at run time rather than compile time.
    * In DipPy, the user can now return a status in the subproblem solve to indicate whether the subproblem was solved exactly. Previously, DipPy solved the subproblem to optimality internally whenever no solution was returned, which is unnecessary if the user's subproblem solver is exact. It also means that the user was previously required to provide a full description of the subproblem.
    * Click [https://projects.coin-or.org/Dip/changeset?old_path=%2Fstable%2F0.91&new_path=%2Fstable%2F0.92 here] to view change set for 0.92.

June 2, 2015

 * DIP [0.91.4](https://projects.coin-or.org/Dip/browser/releases/0.91.4) released.
    * Fixed bugs in examples
    * Updates to dependencies
    * Small bug fixes
    * Click [https://projects.coin-or.org/Dip/changeset?old_path=%2Freleases%2F0.91.3&new_path=%2Freleases%2F0.91.4 here] to view change set for this release.

April 4, 2015
 * DIP [0.91.3](https://projects.coin-or.org/Dip/browser/releases/0.91.3) released.
    * Incorporating fixes for Doxygen documentation
    * Click [https://projects.coin-or.org/Dip/changeset?old_path=%2Freleases%2F0.91.2&new_path=%2Freleases%2F0.91.3 here] to view change set for this release.

March 11, 2015
 * DIP [0.91.2](https://projects.coin-or.org/Dip/browser/releases/0.91.2) released.
    * Fixed issue with master only variable when solving master as an integer program.
    * Added ability to generate multiple columns per iteration with SYMPHONY and Cbc.
    * Click [https://projects.coin-or.org/Dip/changeset?old_path=%2Freleases%2F0.91.1&new_path=%2Freleases%2F0.91.2 here] to view change set for this release.

February 11, 2015
 * DIP [0.91.1](https://projects.coin-or.org/Dip/browser/releases/0.91.1) released.
    * Updating dependencies.
    * Fix for dependency linking
    * Fix to installation with `DESTDIR`
    * Click [https://projects.coin-or.org/Dip/changeset?old_path=%2Freleases%2F0.91.0&new_path=%2Freleases%2F0.91.1 here] to view change set for this release.

January 20, 2015
 * DIP [0.91.0](https://projects.coin-or.org/Dip/browser/releases/0.91.0) released.
    * Multiple parallel modes added
      * Solution of individual subproblems can be parallelized
      * Multiple subproblems can be solved simultaneously
      * Multiple algorithms can be executed in parallel (branch and cut plus one or more decomposition-based algorithms)
    * Warm starting for solutions of subproblems is supported when using [https://projects.coin-or.org/svn/SYMPHONY SYMPHONY] as the subproblem solver.
    * Unbounded feasible regions now supported.
    * Explicit treatment of master-only variables.
    * Click [https://projects.coin-or.org/Dip/changeset?old_path=%2Freleases%2F0.9.12&old=1236&new_path=%2Freleases%2F0.91.0 here] to view change set for this release.

January 4, 2015
 * DIP [0.9.12](https://projects.coin-or.org/Dip/browser/releases/0.9.12) released.
    * Fixed long-standing issues with stand-alone apps
    * Small some bug fixes
    * Click [https://projects.coin-or.org/Dip/changeset?old_path=%2Freleases%2F0.9.11&old=1207&new_path=%2Freleases%2F0.9.12 here] to view change set for this release.

July 10, 2014
 * DIP [0.9.11](https://projects.coin-or.org/Dip/browser/releases/0.9.11) released.
    * Added some new DipPy examples
    * Small bug fixes
    * Click [https://projects.coin-or.org/Dip/changeset?old_path=%2Freleases%2F0.9.10&old=1163&new_path=%2Freleases%2F0.9.11 here] to view change set for this release.

June 25, 2014
 * DIP [0.9.10](https://projects.coin-or.org/Dip/browser/releases/0.9.10) released.
    * Fixes to stand-alone app examples
    * Fixes to Visual studio files for examples to support property pages
    * Click [https://projects.coin-or.org/Dip/changeset?old_path=%2Freleases%2F0.9.9&old=1163&new_path=%2Freleases%2F0.9.10 here] to view change set for this release.

March 7, 2014
  * New stable version [0.91](https://projects.coin-or.org/Dip/browser/stable/0.91)
    * Changes to the DipPy callback interface to make it more user friendly
    * Changes to the application interface
    * Planning for other changes to the internal algorithm

December 17, 2013
 * DIP [0.9.9](https://projects.coin-or.org/Dip/browser/releases/0.9.9) released.
    * Fixes to DipPy build and examples
    * Fixes to allow CGL cuts to be generated from within DipPy branch and price.
    * Click [https://projects.coin-or.org/Dip/changeset?old_path=%2Freleases%2F0.9.8&new_path=%2Freleases%2F0.9.9 here] to view change set for this release.

November 24, 2013
 * DIP [0.9.8](https://projects.coin-or.org/Dip/browser/releases/0.9.8) released.
    * Fixes to DipPy examples
    * Support for dependency linking
    * Click [https://projects.coin-or.org/Dip/changeset?old_path=%2Freleases%2F0.9.7&new_path=%2Freleases%2F0.9.8 here] to view change set for this release.

November 24, 2013
 * DIP [0.9.7](https://projects.coin-or.org/Dip/browser/releases/0.9.7) released.
    * Fixes to DipPy examples
    * Support for dependency linking
    * Click [https://projects.coin-or.org/Dip/changeset?old_path=%2Freleases%2F0.9.6&new_path=%2Freleases%2F0.9.7 here] to view change set for this release.

November 3, 2013
 * DIP [0.9.6](https://projects.coin-or.org/Dip/browser/releases/0.9.6) released.
    * Fixes to allow proper installation of DipPy on Mac OS X
    * Click [https://projects.coin-or.org/Dip/changeset?old_path=%2Freleases%2F0.9.5&new_path=%2Freleases%2F0.9.6 here] to view change set for this release.

November 2, 2013
 * DIP [0.9.5](https://projects.coin-or.org/Dip/browser/releases/0.9.5) released.
    * Small fixes to DipPy
    * Click [https://projects.coin-or.org/Dip/changeset?old_path=%2Freleases%2F0.9.4&new_path=%2Freleases%2F0.9.5 here] to view change set for this release.

October 21, 2013
 * DIP [0.9.4](https://projects.coin-or.org/Dip/browser/releases/0.9.4) released.
    * Fixes to parallel subproblem solution mode with OpenMP
    * Click [https://projects.coin-or.org/Dip/changeset?old_path=%2Freleases%2F0.9.3&new_path=%2Freleases%2F0.9.4 here] to view change set for this release.

October 18, 2013
 * DIP [0.9.3](https://projects.coin-or.org/Dip/browser/releases/0.9.3) released.
   * More updates to build system
    * Click [https://projects.coin-or.org/Dip/changeset?old_path=%2Freleases%2F0.9.2&new_path=%2Freleases%2F0.9.3 here] to view change set for this release.

October 16, 2013
 * DIP [0.9.2](https://projects.coin-or.org/Dip/browser/releases/0.9.2) released.
   * Updates to build system
    * Click [https://projects.coin-or.org/Dip/changeset?old_path=%2Freleases%2F0.9.1&new_path=%2Freleases%2F0.9.2 here] to view change set for this release.

October 3, 2013
 * DIP [0.9.1](https://projects.coin-or.org/Dip/browser/releases/0.9.1) released.
   * Fixes to Python installation
   * Fix to DipPy
    * Click [https://projects.coin-or.org/Dip/changeset?old_path=%2Freleases%2F0.9.0&new_path=%2Freleases%2F0.9.1 here] to view change set for this release.

September 18, 2013
 * DIP [0.9.0](https://projects.coin-or.org/Dip/browser/releases/0.9.0) released.
   * First release from stable [0.9](https://projects.coin-or.org/Dip/browser/stable/0.9).
    * Click [https://projects.coin-or.org/Dip/changeset?old_path=%2Freleases%2F0.8.2&new_path=%2Freleases%2F0.9.0 here] to view change set for this release.

January 23, 2013
 * New stable version [0.9](https://projects.coin-or.org/Dip/browser/stable/0.9).
   * Visual Studio 10 project files added
   * Python-based modeling language DipPy added to Dip source tree
   * DIP can now function as a stand-alone MILP solver with automatic structure detection
   * Updates and fixes to core libraries
   * Updates to build system

Click [OldNews here] for older news
-----


## Examples

The best way to learn how DIP works is to look at the examples provided [here](https://projects.coin-or.org/Dip/browser/trunk/Dip/examples). For DipPy examples, look [here https://projects.coin-or.org/Dip/browser/trunk/Dip/src/dippy/examples]

-----


## Dependencies

DIP links to a number of other COIN projects for additional functionality, including:
 * [Clp](http://projects.coin-or.org/Clp) (the default solver for LP relaxations)
 * [Osi](http://projects.coin-or.org/Osi) (an interface to alternative solvers for solving LP relaxations)
 * [Cgl](http://projects.coin-or.org/Cgl) (for cut generation) 
 * [CoinUtils](http://projects.coin-or.org/CoinUtils) (for reading in MPS files and various utilities)
 * [Cbc](http://projects.coin-or.org/Cbc) (for solving integer subproblems)
 * [SYMPHONY](http://projects.coin-or.org/SYMPHONY) (for solving integer subproblems with warm-starting)
 * [CHiPPS](http://projects.coin-or.org/CHiPPS) (for performing the tree search)

-----


## Getting More Help

 * To report a bug, please submit a [trouble ticket](https://projects.coin-or.org/Dip/newticket). *NOTE: Ticket system is currently disabled due to problems with SPAM. Please post to mailing list (see below)*. Note that to edit these pages or submit a trouble ticket, you must first [register and login](http://www.coin-or.org/usingTrac.html). 

 * There is a DIP user's mailing list for discussion. Please visit the [mailing list home](http://list.coin-or.org/mailman/listinfo/dip) to join or view the archives.

-----


## Other Projects Using DIP
 * OSDip -- A generic block-angular decomposition algorithm is now available as part of the Optimization Services (OS) project. It is based on the Decomposition in Integer Programming (Dip) project jointly with the Optimization Services (OS) project. We call this the OS Dip solver. Users can easily add their own block solver (oracle) without altering the OS Dip Solver code. The user simply creates a separate file containing the oracle class. The user-provided oracle class inherits from the generic OSDipBlockSolver class.  The OS Dip solver is part of the [ApplicationTemplates](https://projects.coin-or.org/CoinBazaar/wiki/Projects/ApplicationTemplates) subproject of [CoinBazaar](https://projects.coin-or.org/CoinBazaar). 
 * Dippy -- In the Department of Engineering Science (The University of Auckland, New Zealand) we have combined DIP with PuLP (a Python-based mathematical programming language) to create Dippy. Using Dippy we can easily create mathematical models and send them to DIP, but we can also implement user functions for advanced branching, solving subproblems, generating cuts, using heuristics, etc directly within PuLP. Thus, Dippy provides the advanced MILP methods of DIP with the ease of use of PuLP. We have used Dippy as a teaching tool to get students "playing" with advanced branching, cut generation and column generation. We have prototyped formulation and solution methods for building financial portfolios, cutting steel to order and planning tours for health and disability advocates. We have also been researching approaches for mitigating antisymmetry in MILPs and are using Dippy as our test environment.
 * IBM -- At IBM Global Technology Services, Business Process Reengineering Department, DIP is utilized as the optimization framework for the extremely large-scale National Workforce Management, Cross-Training and Scheduling Project. Ongoing performance improvements are being carried out by experimenting on initial dual vector estimation to prevent bad starting lower bounds; intermediary dual vector manipulation to avoid parallel columns, degeneracy and to bring smarter columns; and finally, subproblem selection for acceleration purposes. DIP is planned to be used in the Workcell Determination and Back-up Strategies Project, too. Contact Person: Alper Uygur <alperuygur`@`gmail.com>

-----


## Licensing and Authors

DIP is written in C++ and is distributed as open source code under the [Eclipse Public License (EPL)](http://www.opensource.org/licenses/eclipse-1.0.php).  It is available from the [COIN-OR initiative](http://www.coin-or.org/).  

The primary authors of the code are:
 * [Matthew Galati](http://coral.ie.lehigh.edu/~magh)
 * [Ted Ralphs](http://coral.ie.lehigh.edu/~ted)
 * [Jiadong Wang](http://coral.ie.lehigh.edu/~jiadongwang/)

The conceptual designers and maintainers of the code are [Matthew Galati](http://coral.ie.lehigh.edu/~magh) and [Ted Ralphs](http://coral.ie.lehigh.edu/~ted) of the [COR`@`L Lab](http://coral.ie.lehigh.edu/) at Lehigh University.