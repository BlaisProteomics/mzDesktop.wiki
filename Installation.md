mzDesktop is provided as a Python code package and as a self-contained [py2exe](www.py2exe.org) executable; both are designed for easy installation.

### Install Using Python

To run the mzDesktop GUI environment using a pre-existing version of Python, you must first install the software packages that it requires in order to run:
* [wxPython](https://wxpython.org/) 
* [The Multiplierz library](github.com/maxalex/multiplierz) : Download the wheel package from the [multiplierz SourceForge page](https://sourceforge.net/projects/multiplierz/files/multiplierz/multiplierz/).

Once this is installed, [clone the mzDesktop repository](https://help.github.com/articles/cloning-a-repository/) to a convenient directory on your own computer.  To run mzDesktop, just execute mzDesktop.py in the base mzDesktop directory.

**Note**: The MS data access modules underlying mzAPI are installed differently by executable mzDesktop and the Python multiplierz library.  The troubleshooting steps below are for the executable version of mzDesktop only; if you're having problems with RAW/WIFF/D file access in Python-mode mzDesktop, see the [troubleshooting steps for the Multiplierz library](https://github.com/MaxAlex/multiplierz/wiki/Installation).

### Install to Executable

The self-contained executable version of mzDesktop is available at the [multiplierz SourceForge page](https://sourceforge.net/projects/multiplierz/).  Simply download and run the installer; note that the installer will prompt for details on your Mascot server setup, if applicable.

##### Troubleshooting for Executable mzDesktop

When you run mzDesktop, a terminal window will appear behind the main GUI interface; if something appears to not be working, this may provide useful error messages.

If you encounter errors in operations that involve reading MS data files (e.g., using the Data Viewer, MGF extraction), it is potentially due to a misconfiguration in the proprietary data format access modules.  

Issues with RAW file access are usually solved by re-running the MSFileReader installer (provided by Thermo Scientific.)  This can be found in your mzDesktop directory; 'MSFileReader_x86_x64_v3.0SP3.exe`.  

To diagnose issues with other data formats, open an [administrator command prompt](https://technet.microsoft.com/en-us/library/cc947813%28v=ws.10%29.aspx) and run mzDesktop with the argument

    mzDesktop.exe --run_register_interfaces

This will re-run the data access setup routine and attempt to resolve configuration and installation issues; it may also prompt for additional steps that are required for proper installation.

If you encounter issues not discussed here, please contact <williamM_alexander@dfci.harvard.edu>.