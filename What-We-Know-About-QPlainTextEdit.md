 ---
<details>
<summary>Table of Contents</summary>

- [Introduction](#introduction)
- [QPlainTextEdit or QTextEdit](#qplaintextedit-or-qtextedit)
- [Interactions](#interactions)
- [Things Worth Knowing](#things-worth-knowing)
- [AASI](#aasi)
- [Screenshots](#screenshots)

</details>

## Introduction

A plain text edit or QPlainTextEdit is a more or less rectangular area on a GUI that typically:

* has space for user input and is used for that
* has multiple lines
* holds plain text, no fonts, colors or other formatting per character

It is a close cousin of the QTextEdit, with the rich text parts taken out. What you get
in exchange is speed: it handles large amounts of text well, which makes it the usual
choice for log windows, code, and other plain text.

Now we will look deeper into the topic of QPlainTextEdits, and talk a bit about how
they share many features with many other widgets.

After a widget is created we can change many of its characteristics ( and some of these can
also be set up in its __init__, but changing at a later runtime is more general )

These characteristics are part of the widget's state.  Some are related to appearance. For example:

* size
* font
* line wrap
* read only or not

Others are related to user actions the widget can detect and act on

* text changed
* cursor position changed
* number of lines ( blocks ) changed

Different widgets may have different appearance and action states, depending on their intended use.

The code for the tab is:  tabs/basic_widgets/tab_q_plain_text_edit.py
 but is better viewed
in your own IDE.

## QPlainTextEdit or QTextEdit

If you have used the QTextEdit most of what you know carries over.  The differences:

| QTextEdit | QPlainTextEdit |
|---|---|
| setText() | none -- use setPlainText() |
| append() | appendPlainText(), appendHtml() |
| setHtml(), toHtml() | none, only appendHtml() and it is limited |
| setTextColor(), setFontPointSize() ... | none, the whole widget has one font |
| 4 line wrap modes | NoWrap and WidgetWidth only |
| scrolls by pixel | scrolls by line, faster on big text |
| no limit on lines | setMaximumBlockCount() |
| | blockCount() and the blockCountChanged signal |
| | centerCursor(), setCenterOnScroll() |

Rule of thumb: if you need formatting use a QTextEdit, otherwise use a QPlainTextEdit.

## Interactions
Interaction to try on this tab:

 * enter and edit text, watch the label below the widget track line, column and block count
 * search up and down, the search wraps around at the ends
 * use the buttons to set, insert, append, copy and move around in the text
 * press mutate until you get the block limit, then press append_log_lines a few times
 * press mutate until you get the custom context menu, then right click in the widget
 * poke around -- do not forget to look at the gui

To see and change the state use the mutate/examine button and read the code in the mutate_x methods.
The documentation is in the code.  Coverage is not complete, work continues.

You can use the wat-inspect to find out more or dive into the documentation which is all over the web.

## Things Worth Knowing

* **Lines are blocks.**  Qt calls each line ( paragraph really ) a block.
  `cursor.blockNumber()` is the 0 based line the cursor is on,
  `document().findBlockByNumber( n )` gets a line, and `block.next()` walks through them.
  With wrap on, one block may show on screen as several lines.

* **The log window pattern.**  `setMaximumBlockCount( n )` plus `appendPlainText()`
  keeps only the last n lines, old ones drop off the top.  0 means no limit.

* **Two different line separators.**  `toPlainText()` puts `\n` between lines but
  `textCursor().selectedText()` uses ` ` ( the unicode paragraph separator ).
  Convert before you use selected text.

* **moveCursor() is a shortcut.**  `widget.moveCursor( QTextCursor.MoveOperation.End )`
  does the textCursor(), movePosition(), setTextCursor() dance in one call.

## AASI
Ask A Simulated Intelligence ( AI )  Sites like ChatGPT do a pretty good job on QT.  Here is a prompt that we have found useful:

Suppose you are an experienced Python QT developer.  I need help with a QT widget, QPlainTextEdit.
I would like to modify the widget so that ..( it shows line numbers in a margin )...  Can you give me the code that will do that, please
include a version that makes the change at create time, and another that makes the modification after the
widget is created.  Please include error checking code, if applicable.

Some other questions worth asking:

* When should I use a QPlainTextEdit instead of a QTextEdit?
* I have a QPlainTextEdit used as a log window, how do I keep it from growing forever?
* I have a QPlainTextEdit, what signals does it emit and what arguments come with each?

## Screenshots
We do not do screenshots for most widgets, but do have a few representative ones at: [[ScreenShots]]


---