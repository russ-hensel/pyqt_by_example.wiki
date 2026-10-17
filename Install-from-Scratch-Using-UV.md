I have been doing some installs from scratch using uv on "blank" machines and have some notes that might be helpful.

## Make a Virtual Environment.
There are several ways to do this.  I think I do it the hard way with a virtual environment in my home directory and my code in another directory.
( I do this because the home directory is on an ssd with limited space, my code is on an 8TB drive, but spinning rust and slow by comparison.  Thus Python and dependencies are loaded fast, and only my code is loaded more slowly.  I also reused virtual environments across many projects.  Modern virtual environments are often done for each project, Take that approach if you wish )

* Google uv install and install from their site using their instructions.
* Run  "**uv self update**"
* cd to the directory one level above where you want your virtual environment.  I have a special directory under ~ for this where I keep many virtual environments, but do whatever you want.
* run "**uv venv   name_for_env  --python_version**"  ex:  "**uv venv py_for_pyqt_by_example ----python 3.14**"  would be an environment for this project using python 3.14
* source into the environment ex: from the directory above the environment -> **"py_for_pyqt_by_example/bin/activate"**  or use the full path to py_for_pyqt_by_example/bin/activate 
* the command "**which python**" should now show a python in the virtual environment.
* do the rest of the commands from a terminal in this environment.
* Install spyder with "**uv pip install spyder**"
* Add the spyder-terminal with "**uv pip install spyder-terminal**" A useful add on to Spyder 
* Add more dependencies, can be done all at once:
  * You can edit this next bit, according to the comments the
  * copy and paste into terminal in one blow.
<pre>
    # one or more of next two
    uv pip install  pyqt5          # already installed if you have spyder
    uv pip install  pyqt6          # only if wanted, app should run on qt5
                                        # except for a few tabs
    
    # then 
    
    uv pip install qtpy                  # for qt 5/6 compatibility
    # other know dependencies 
    uv pip install  wat-inspector
    uv pip install  pyqtgraph
    uv pip install  matplotlib
</pre>

* Run ( from the project directory "python main.py" ) and add any dependencies I have missed, run again till it works

