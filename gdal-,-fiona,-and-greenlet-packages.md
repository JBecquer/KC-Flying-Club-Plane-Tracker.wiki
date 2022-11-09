gdal and fiona packages will require their own special process


This link provides windows binaries for python extension packages: https://www.lfd.uci.edu/~gohlke/pythonlibs/

Find and download the appropriate package for your system and python version
NOTE: "cp###" relates to the python version. Ex: cp311 is for python 3.11

Once downloaded, use pip install to bring the package into python. 
    
(Make sure to activate the virtual environment if being used. Save .whl files into the venv file and pip install from there)

gdal first, then fiona. Once both have been installed greenlet can be installed as well.