# Reconstruction with CLARA
To run clara, you first have to install it. The installation process will automatically download coatjava (you can specify the version number).

## CLARA Installation
To install clara, run the following commands (with tcsh shell):
```tcsh
wget --no-check-certificate https://claraweb.jlab.org/clara/_downloads/install-claracre-clas.sh
chmod +x install-claracre-clas.sh
setenv CLARA_HOME $PWD/myClara/
./install-claracre-clas.sh -v 4a.5.5
```
where "myClara" is the name of the directory where you want clara installed (note that it does not exist yet - it will be created automatically during installation) and "4a.5.5" is the coatjava tag that you want to use.