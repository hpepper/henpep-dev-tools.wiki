
## References
* http://doc.qt.io/qt-5/qtwidgets-mainwindows-application-example.html
* http://doc.qt.io/qt-5/qtwidgets-tutorials-notepad-example.html
* http://doc.qt.io/qt-5/examples-widgets.html
* http://doc.qt.io/qt-5/mainwindow.html


Source: https://forum.qt.io/topic/47930/main-window-class-vs-widget-class/4
When working with widgets the practical choice is between QMainWindow, QWidget and QDialog.

The QDialog choice is obvious for, well, dialogs. It includes and exec() method to start a local loop and has methods to standard dialog actions - accept and reject (ok/cancel).

QMainWindow has features for building a main app experience. It has built-in specialized layout for housing status and tool bars. It also has a powerful docking capabilities for creating dynamic app layouts using QDockWidgets.

QWidget is the generic choice when you don't need any of the above capabilities. This is often true for various tool windows, widgets meant to be embedded in the QDockWidgets and all the windows types that don't have rich widget-based UI eg. games or visualization windows.

Depending on an app type there's usually a single QMainWidget used for the main app window, several smaller QWidget based windows as docks, visualization and tool windows and occasional QDialogs for "talking" to the user.

# Code Documentation

* http://doc.qt.io/qt-5/qdoc-guide-writing.html

#### qdoc: could not exec '/usr/lib/x86_64-linux-gnu/qt4/bin/qdoc': No such file or directory
A: You have to run the local install instead of the system install
 ~/Qt/5.11.2/gcc_64/bin/qdoc project.qdocconf



# Area

### QMainWindow
* http://doc.qt.io/qt-5/qtwidgets-mainwindows-application-example.html
* https://forum.qt.io/topic/53814/qlayout-attempting-to-add-qlayout-to-mainwindow-which-already-has-a-layout-solved/4
  * setCentralWidget(central);


## Layout 
### QGridLayout
* https://www.bogotobogo.com/Qt/Qt5_GridLayout.php
* http://doc.qt.io/qt-5/qgridlayout.html#details

* I seems that grid layout need to be in a QWidget.
* By default items will be arranged according to the flow property. The default value of the flow property is GridLayout.LeftToRight.


# Troubleshooting

#### invalid use of incomplete type 'class QStatusBar'
See: https://forum.qt.io/topic/58057/solved-invalid-use-of-incomplete-type-class-ui-mainwindow/2

Was missing: #include <QStatusBar>