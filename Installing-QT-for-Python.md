Our requirements.txt is just text, do not use to install.  In fact you are not intended to install, but to download and run from an IDE.  We like Spyder ( one reason is that we have nice outlining features in Spyder that so far do not work in any IDE we know of ).  We assume you can program in Python so the directions here are just an outline.  (We have not done this on window or mac, so what follows is based on Linux )
* Assuming you are starting from scratch
    * Install UV, it is pretty much one curl command : https://docs.astral.sh/uv/getting-started/installation/
    * update uv: `uv self update`
    * Get the code from the repo ( a zip is easy, unzip and move to where you want )
    * Use UV to install Python ( 3.12 is nice and plays well with Spyder ): `uv python install 3.12`
    * With UV create a venv inside the project:
        * `cd pyqt_by_example`
        * `uv venv`
    * activate the venv:
        * `source .venv/bin/activate`
    * With UV Install Spyder in the venv. ( or use a different IDE ) `uv pip install spyder`
    * Look in requirements.txt and install the rest of the dependencies [FIXME: automatically install, perhaps in requirements.toml]
    * Open Spyder in the venv.
    * With Spyder open the pyqt_by_example project.
    * Run `main.py`



This is what we used to know when we used anaconda:


============== old version follows ================


Actually we do not know much about installing qt5 but we do know how we
got qt5 on our systems. 

We use the Anaconda Python application with Spyder ( and we run Spyder as our IDE )
doing this we find qt5 just works.

If you want to install qt5 some other way there is lots out there on the web.

We have begun to use uv.  It seems to work well and does not require Anaconda.  It will install both Python and perhaps QT.
Its virtual environment support is first class.  It is very fast 

If you find something that works well for you please add it to this page.

 
 * Related Tabs: 
    * [[Building a GUI Desktop Calculator]]  


Contributions from others:
     help us out here 

