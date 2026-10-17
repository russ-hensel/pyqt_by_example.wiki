<details>
<summary>Table of Contents</summary>

- [Introduction](#introduction)
- [Interactions](#interactions)
- [AASI](#AASI)
- [ScreenShot](#screenshot)

</details>

## Introduction
  
A text edit or QTextEdit is a more or less rectangular area on a GUI that typically:

* has space for user input and is use for that
* has multiple lines
 

It is a lot like a QLineEdit, but that widget is for a single line.

Now we will look deeper into the topic of QTextEdits, and talk a bit about how
buttons share many features with many other widgets.

After a widget is created we can change may of its characteristics ( and some of these can
also be set up in its __init__, but changing at a later runtime is more general )

These characteristics are part of the widgets state.  Some related to appearance. For example:

* size 
* font
* colors

Others are related to user actions the widget can detect and act on  

* return pressed 
* get focus

Different widget may have different appearance and action states, depending on their intended use.

The code for the tab is:  .....
 but is better viewed
in your own IDE.

## Interactions
Interaction to try on this tab:
 
 * enter and edit text
 * hover look for tool tips
 * poke around -- do not forget to look at the gui 

To see and change the state use the mutate/examine button and read the code in the mutate_x methods.  
the documentation is in the code.  Coverage is not complete, work continues.

You can use the wat-inspect to find out more or dive into the documentation which is all over the web.
 
## AASI
Ask A Simulated Intelligence ( AI )  Sites like ChatGPT do a pretty good job on QT.  Here is a prompt that we have found useful:

Suppose you are an experienced Python QT developer.  I need help with a QT widget, QPushButton.
I would like to modify the widget so that ..( the background color is red )...  Can you give me the code that will do that, please
include a version that makes the change at create time, and another that makes the modification after the
widget is created.  Please include error checking code, if applicable.
 
## Screenshots 
We do not do screenshots for most widgets, but do have a few representative ones at: [[ScreenShots]]
  




