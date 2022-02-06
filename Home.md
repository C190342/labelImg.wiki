## 3. Installation.
### 3.1. Prerequisites.
The installation below is used for Windows OS with Anaconda. Therefore, we need to install Anaconda to have an Anaconda terminal.

Follow the link below to install Anaconda in Windows:

* [https://docs.anaconda.com/anaconda/install/windows/](https://docs.anaconda.com/anaconda/install/windows/)

Follow the link below to download Anaconda in Windows:

* [https://www.anaconda.com/products/individual#download](https://www.anaconda.com/products/individual#download)
### 3.2. Installing LabelImg in Windows with Anaconda.
Install Anaconda as described in the above session.

**Create a new environment in Anaconda.**

We should create a new environment instead of using the base environment in Anaconda to avoid conflict of versions while installing the packages. Because the current LabelImg packages requires the older version of python (< 3.8.x). Therefore, creating a new separate environment can avoid the error conflict when there are two versions of python in a same environment.

Do the following commands:

* `conda create -n env_name`

* `conda activate env_name`

E.g:

* `conda create -n labelimg`

* `conda activate labelimg`
### 3.3. Install python/tensorflow.
Please note that we only install the python version which is older than 3.8.x because the latest tensorflow version is not compatible with python version > 3.8.0.

Do the following commands:

Install python (version < 3.8.x):

* `conda install python=3.7.0`

Install tensorflow:

* `conda install tensorflow`
_★ this command will install the latest version of tensorflow_
### 3.4. Install pyqt and lxml.
These are prerequisite packages needed to be imported before running labelImg.

Install pyqt 5:

* `conda install pyqt=5`

Install lxml:

* `conda install -c anaconda lxml`
### 3.5. Install labelImg package.
Download package github labelImg from [https://github.com/tzutalin/labelImg](https://github.com/tzutalin/labelImg) and extract into folder.

Change the current directory to the folder of labelImg.

* `cd path_to_lablelImg_folder`

e.g:

* `cd C:\Users\ANH\Documents\Anotation\labelImg`

Do the following command:

* `pyrcc5 -o resources.py resources.qrc`

Also, to avoid manually changing the location of resources.py file, we can use the command below instead (as suggested by Jaggu):

* `pyrcc5 -o libs/resources.py resources.qrc`

This command will create a resource.py file in folder labelImg. This file will be moved to the libs folder in the next step.

Change the location of resources.qrc and resource files to libs folder (libs folder is in labelImg folder). Please note that this step is very important to have a successful installation of labelImg.

Finally, do the below command:

* `python labelImg.py`

Then it opens a window of labelImg app. In View menu, tick Auto Save Mode — this will make the output files are automatically saved in Dir Folder. Output files are saved in XML format as default.

***

## 4. Open labelImg after the first installation.
Open anaconda terminal;

Change the current directory to the labelImg folder (please remember to change the current directory path in anaconda to the labelImg folder when opening this tool):

* `cd path_to_lablelImg_folder`

Do the follow command:

* `python labelImg.py`