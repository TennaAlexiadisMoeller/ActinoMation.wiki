# 1. How to install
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

**1.** You can maneuvre through the notebook either by using the scroll-function on your mouse or by using the arrow keys.

**2.** When you are in a notebook there are pictures, text and executable cells. The executable cells are recognisable byt the “In [ ]” next to it. 

![](https://github.com/TennaAlexiadisMoeller/ActinoMation/blob/main/wiki_images/executable.png)

_Note: If there is a number in the squared bracket this means the cells has been run. The number indicates the what number cell that it is to be run in this notebook. Here it is the first cell that has been executed. If there is a * it means it is currently running or waiting for a prior cell to finish so it can run._

**3.** Once you reach to such a cell, you can execute it in two ways. The easiest is by holding “Shift” and clicking “Enter”. You can also find “Cell -> Run Cells”. 

**4.** All notebooks will have a number of executable cells with a “Initialization Cell” and a checked box in the upper right corner. This means they have been set to be executed once the document is loaded and the user does therefore not need to execute them themselves. 

**5.** The first cell you meet in both notebooks where you have to act, is the one below:
![](https://github.com/TennaAlexiadisMoeller/ActinoMation/blob/main/wiki_images/First_cell_large.png)

Here you will not need to execute the cell, but rather click the “Upload” button and upload a file similar to the example file shown.

**5.1** _special for conjugation_: After uploading the file of interest, the next cell will be an executable where three windows will appear. Here you will have to choose the combinations of interest.

![](https://github.com/TennaAlexiadisMoeller/ActinoMation/blob/main/wiki_images/Picture%201.png)

**6.** Next comes the six cells you have to execute. These generates the meta data, e.g. list of volumes and setup on the Opentrons, that you need for the run.

**7.** The final cell is also an executable cell, but a bit different. Once you execute it, you will se a prompt for you to write your email address. Here you will first have to execute, then you click inside the textbox area and write your email address. Once done you click “Submit” and you are done with the notebook.

![](https://github.com/TennaAlexiadisMoeller/ActinoMation/blob/main/wiki_images/Picture%202.png)

**8.** Congratulations you should now have a .zip file of all necessary information.

![](https://github.com/TennaAlexiadisMoeller/ActinoMation/blob/main/wiki_images/zip_file_large.png)

# 3. How to add your protocol in the Opentrons GUI
Once you have your .zip file you will need to move the .py protocol to the GUI on the robot.

**1.** Ensure your file is on the computer attached to the robot.

**2.** Locate the Opentrons software on the computer and make sure you are on the "protocols" tab.

![](https://github.com/TennaAlexiadisMoeller/ActinoMation/blob/main/wiki_images/OT_import.png)

**3.** Press "import" and either drag your protocol or press "Choose file".

![](https://github.com/TennaAlexiadisMoeller/ActinoMation/blob/main/wiki_images/OT_choose_file.png)

**4.** You can now press the three small dots at the corner of your protocol and choose "start setup". This will ask you to choose your robot and the GUI will guide you the rest of the way.

![](https://github.com/TennaAlexiadisMoeller/ActinoMation/blob/main/wiki_images/OT_start_setup.png)

Enjoy!
