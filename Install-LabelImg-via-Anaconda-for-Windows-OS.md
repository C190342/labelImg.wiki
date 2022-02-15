## 1. Installation.
### 1.1. Prerequisites.
The installation below is used for Windows OS with Anaconda. Therefore, we need to install Anaconda to have an Anaconda terminal.

Follow the link below to install Anaconda in Windows:

* [https://docs.anaconda.com/anaconda/install/windows/](https://docs.anaconda.com/anaconda/install/windows/)

Follow the link below to download Anaconda in Windows:

* [https://www.anaconda.com/products/individual#download](https://www.anaconda.com/products/individual#download)
### 1.2. Installing LabelImg in Windows with Anaconda.
Install Anaconda as described in the above session.

**Create a new environment in Anaconda.**

We should create a new environment instead of using the base environment in Anaconda to avoid conflict of versions while installing the packages. Because the current LabelImg packages requires the older version of python (< 3.8.x). Therefore, creating a new separate environment can avoid the error conflict when there are two versions of python in a same environment.

Do the following commands:

* `conda create -n env_name`

* `conda activate env_name`

E.g:

* `conda create -n labelimg`

* `conda activate labelimg`
### 1.3. Install python/tensorflow.
Please note that we only install the python version which is older than 3.8.x because the latest tensorflow version is not compatible with python version > 3.8.0.

Do the following commands:

Install python (version < 3.8.x):

* `conda install python=3.7.0`

Install tensorflow:

* `conda install tensorflow`
_★ this command will install the latest version of tensorflow_
### 1.4. Install pyqt and lxml.
These are prerequisite packages needed to be imported before running labelImg.

Install pyqt 5:

* `conda install pyqt=5`

Install lxml:

* `conda install -c anaconda lxml`
### 1.5. Install labelImg package.
Download package github labelImg from [https://github.com/tzutalin/labelImg](https://github.com/tzutalin/labelImg) or [here](https://github.com/C190342/labelImg/archive/refs/tags/v1.8.1.zip) and extract into folder.

Change the current directory to the folder of labelImg-1.8.1.

* `cd path_to_labelImg-1.8.1_folder`

e.g:

* `cd C:\Users\ANH\Documents\Anotation\labelImg-1.8.1`

Do the following command:

* `pyrcc5 -o resources.py resources.qrc`

Also, to avoid manually changing the location of resources.py file, we can use the command below instead (as suggested by Jaggu):

* `pyrcc5 -o libs/resources.py resources.qrc`

This command will create a resource.py file in folder labelImg-1.8.1. This file will be moved to the libs folder in the next step.

Change the location of resources.qrc and resource files to libs folder (libs folder is in labelImg-1.8.1folder). Please note that this step is very important to have a successful installation of labelImg.

Finally, do the below command:

* `python labelImg.py`

Then it opens a window of labelImg app. In View menu, tick Auto Save Mode — this will make the output files are automatically saved in Dir Folder. Output files are saved in XML format as default.

***

## 2. Open labelImg after the first installation.
Open anaconda terminal;

Change the current directory to the labelImg-1.8.1 folder (please remember to change the current directory path in anaconda to the labelImg-1.8.1 folder when opening this tool):

* `cd path_to_labelImg-1.8.1_folder`

Do the follow command:

* `python labelImg.py`

***

## 3. Converters

Download converters.zip [here](https://github.com/C190342/labelImg/files/8066919/converters.zip) and extract into folder.

### 3.1. Convert Yolo to XML
PIL is a python based library that makes working with images much easier. PIL can be installed by running the following two commands:
* `python -m pip install --upgrade pip`

* `python -m pip install --upgrade Pillow`

Running the Yolo to XML Script

Once the dependencies are installed, change into the directory that holds the script.


The script will ask you for the path to the folder that holds both the images and .txt yolo format (these are expected to exist in the same folder).


It will also ask for the path to the class names. This file is usally named something like "classes.txt" or "obj.names"


On a mac, the easiest way of getting the file path is by dragging and droping the folder and file onto the terminal window when prompted for each.

Once the script has run, it will create a new folder in the same directory that holds the images that is called "XML". A new folder is created to prevent any issues where a program like "LabelImg" may have trouble firguring out what format to save any newly labeled images in.

Running the following command will run the script and from there, start converting your files:
* `cd path_to_[convert-yolo-to-xml]_folder`

* `python convert-yolo-to-xml.py`

### 3.2. Resize Images

PIL is a python based library that makes working with images much easier. PIL can be installed by running the following two commands:

* `python -m pip install --upgrade pip`

* `python -m pip install --upgrade Pillow`

If you want to resize your images to save on storage space or speed up load times while using online GPU solutions like CoLab. You can use this script to shrink the size of the image, all while keeping the correct aspect ratios so that images aren't distorted. It will also automatically convert all the files that are run through this script to a ".jpeg" format.

This will ask you for the folder containing the images you want to resize (it is best if they are first copied into a new folder from the original images, incase you decide you still want to use the full scale images at some point down the road).

The next thing it will ask you for is the maximum size (in pixels) that you want to images to be. Note, the aspect ratio will be kept so that the images don't look distorted.

Running the following command will run the script and from there, start converting your files:

* `cd path_to_[resize-images]_folder`
* `python resize-images.py`
