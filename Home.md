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

# Creating SystemC Applications
This procedure is also described in the INSTALL file provided with the Core SystemC distribution (see the "Creating SystemC Applications" section).  The following steps are specific to Visual Studio Community 2017.

Select File --> New Project... from the main menu.

![](https://github.com/torochashu/vs2017_sysc_scv/blob/master/wiki/images/create_app_1.png)

Go to the Visual C++ section and select Windows Desktop --> Windows Console Application.  Name the solution and create a directory and Git repository if desired.

![](https://github.com/torochashu/vs2017_sysc_scv/blob/master/wiki/images/create_app_2.png)

An empty <ProjectName>.cpp will automatically be created and opened.  Select Project --> <ProjectName> Properties... from the main menu.

![](https://github.com/torochashu/vs2017_sysc_scv/blob/master/wiki/images/create_app_3.png)

From the C/C++ tab, select the Language properties and set "Enable Run-Time Type Information" to Yes.  RTTI is described [here](https://docs.microsoft.com/en-us/cpp/cpp/run-time-type-information?view=vs-2017).

![](https://github.com/torochashu/vs2017_sysc_scv/blob/master/wiki/images/create_app_4.png)

From the C/C++ tab, select the Command Line properties and add "/vmg" to the "Additional Options" box.  Click Apply.  This switch is described [here](https://docs.microsoft.com/en-us/cpp/build/reference/vmb-vmg-representation-method?view=vs-2017).

![](https://github.com/torochashu/vs2017_sysc_scv/blob/master/wiki/images/create_app_5.png)

From the Linker tab, select the Input properties and type "SystemC.lib" in the "Additional Dependencies" box.  Click OK.

![](https://github.com/torochashu/vs2017_sysc_scv/blob/master/wiki/images/create_app_6.png)

From the C/C++ tab, select the General properties and type the path to the SystemC "src" directory in the "Additional Include Directories" box.  Click OK.

![](https://github.com/torochashu/vs2017_sysc_scv/blob/master/wiki/images/create_app_7.png)

From the Linker tab, select the General properties and type the path to the **_static_** SystemC library in the "Additional Library Directories" box.  You can select either the Debug or Release library.  Click OK.

![](https://github.com/torochashu/vs2017_sysc_scv/blob/master/wiki/images/create_app_8.png)

Click OK in the Property Pages window to go back to the empty .cpp file.  Replace the contents of the file with the following.  Make sure the Solution Configuration and Platform is set to Debug/x64 or else you might get strange errors like "cannot open source file systemc."  Select Build --> <ProjectName> Build from the main menu and verify that it is successful.

![](https://github.com/torochashu/vs2017_sysc_scv/blob/master/wiki/images/create_app_9.png)

Set a breakpoint by double-clicking the area next to line 12 where it says "return 0;" (you'll see a red circle when you do this).  Then click "Local Windows Debugger" to run the program.  The breakpoint halts the program at the end to keep the console window from closing so you can see the output.

![](https://github.com/torochashu/vs2017_sysc_scv/blob/master/wiki/images/create_app_10.png)

You should see the SystemC header and the line "Hello, SystemC!" printed on the screen if everything was successful.  (You might have to click on the console in the Windows Taskbar to see it.)  Click "Continue" to let the program finish executing and close the console.

![](https://github.com/torochashu/vs2017_sysc_scv/blob/master/wiki/images/create_app_11.png)

