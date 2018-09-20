# Introduction
This repository contains the [Core SystemC 2.3.2 Language and Examples](http://www.accellera.org/downloads/standards/systemc) and [SystemC Verification Library 2.0.1](http://www.accellera.org/downloads/standards/systemc) compiled with Microsoft Visual Studio Community 2017.  The source code has also been checked in, unmodified, for your convenience.

# Rebuilding the Libraries
For your convenience, the compiled SystemC.lib libraries have been checked in to the repository.  They can be found [here](https://github.com/torochashu/vs2017_sysc_scv/tree/master/systemc-2.3.2/msvc10/SystemC/x64).  Follow the steps below if you want to rebuild them.

### Core SystemC Language and Examples
The procedure below is described in [INSTALL](https://github.com/torochashu/vs2017_sysc_scv/blob/master/systemc-2.3.2/INSTALL).

Double-click on SystemC.sln found in systemc-2.3.2\msvc10\systemc to build the SystemC.lib libraries.
![](https://github.com/torochashu/vs2017_sysc_scv/blob/master/wiki/images/core_build_1.png)

A "Retarget Projects" dialog box will open.  Accept all of the default settings and click OK.
![](https://github.com/torochashu/vs2017_sysc_scv/blob/master/wiki/images/core_build_2.png)

Select Build-->Build SystemC from the main menu.  You will need to do this 4 times: Debug/x64, DebugDLL/x64, Release/x64, and ReleaseDLL/x64.
![](https://github.com/torochashu/vs2017_sysc_scv/blob/master/wiki/images/core_build_4.png)
![](https://github.com/torochashu/vs2017_sysc_scv/blob/master/wiki/images/core_build_3.png)
![](https://github.com/torochashu/vs2017_sysc_scv/blob/master/wiki/images/core_build_7.png)
![](https://github.com/torochashu/vs2017_sysc_scv/blob/master/wiki/images/core_build_5.png)
![](https://github.com/torochashu/vs2017_sysc_scv/blob/master/wiki/images/core_build_6.png)

### SystemC Verification Library (SCV)
**_This section is TBD._**