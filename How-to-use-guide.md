# 1. How to install and establish connection with the Opentrons 2

All of the .py scripts will need to stay in the folders as they work with the respecitve init.py files. The outmost folders should look like this:

![](https://github.com/TennaAlexiadisMoeller/ActinoMation/blob/main/wiki_images/Outmost_folders_large.png)
_Note; the folder name “PhD_project” is what it is saved as on this local computer. From the download on the GitHub the folder name will be “ActinoMation”._

Dependencies so far found necessary to install on your computer, if not run through Anaconda Jupyter Notebook, are:

* _ipywidgets_
* _opentrons_
* _pyisemail_
* _xlsxwriter_

To install the necessary packages through a notebook, write the following code:

`!pip install ipywidgets`

`!pip install opentrons`

`!pip install pyisemail`

`!pip install xlsxwriter`

Remove the "!" if in terminal.


# 2. How to operate the notebook

You can maneuvre through the notebook either by using the scroll-function on your mouse or by using the arrow keys. When you are in a notebook there are pictures, text and executable cells. The executable cells are recognisable byt the “In [ ]” next to it. 

![](https://github.com/TennaAlexiadisMoeller/ActinoMation/blob/main/wiki_images/executable.png)
