# 1. How to install and establish connection with the Opentrons 2

All of the .py scripts will need to stay in the folders as they work with the respecitve init.py files.

Dependencies so far found necessary to install on your own computer, if not run through Anaconda Jupyter Notebook, are:

* _ipywidgets_
* _opentrons_
* _pyisemail_
* _xlsxwriter_

To be able to use the Opentrons Raspberry Pi from your computer, follow the steps provided by Opentrons:
1. [Setting up SSH access to the OT2](https://support.opentrons.com/s/article/Setting-up-SSH-access-to-your-OT-2)
2. [Connecting to the OT2 through SSH](https://support.opentrons.com/s/article/Connecting-to-your-OT-2-with-SSH)(https://support.opentrons.com/s/article/Setting-up-SSH-access-to-your-OT-2)

Once connection is established, you can either do the following step on your computer through the SSH or on the local computer connected to the Opentrons.

To install the necessary packages through the notebook, write the following code:

`!pip install ipywidgets`

`!pip install opentrons`

`!pip install pyisemail`

`!pip install xlsxwriter`

Remove the "!" if in terminal.

For some Opentrons this method will not work and the user should instead open a notebook and write it as:

`!jupyter nbextension install --py PACKAGE --user`

`!jupyter nbextension enable --py PACKAGE`

# 2. How to e
