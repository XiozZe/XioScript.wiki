# How to use

A new button has appeared on the main page of your company, called "Show XF". Pressing it will do two things: first it shows the XioFunctionsMenu with buttons to activate a XioFunction or a XioExtension, and second it enables you to select subdivisions from your unit list.

## Using a XioExtension

The buttons in the XioFunctionsMenu are toggle button: when the button is white, the XioExtension is on, and when it is grey, it is off. XioExtensions are functions that fire automatically when you visit specified pages. The data in the local storage of the browser will track which XioExtensions are on and which are off. Hover your mouse over the button in the XioFunctionsMenu to see a tooltip with the description of the function.

## Using a XioFunction

Most XioFunctions require you to select some subdivisions first. To select one subdivision, simply click somewhere in the row of a subdivision. It is also possible to select multiple subdivisions. You can do that the same way as selecting units in a RTS-game: press the mouse-button down, move your mouse, release the mouse-button and you have selected your subdivisions. Selected subdivisions are marked by their yellow background. 

Then, press the button in the XioFunctionMenu of the XioFunction you want to use. It will first filter out the subdivisions that do not match the required subdivision type, in case you have accidentally selected the wrong ones. During the function all XioFunction buttons are disabled. If you want to know how the progress is going, open your browser console (F12). Refreshing the page will cancel the function, although pages already changed will stay that way.

To know what a XioFunction actually does, hover your mouse over the XioFunction button. A tooltip will appear with the description of the XioFunction made by his creator. 

Some XioFunctions may use a variable that you have to put in yourself after pressing the button. In that case a dialog will appear where you have to fill in the requested variable. By press "Go", the function will continue to work with your given variable. You can cancel this XioFunction by closing the dialog.

There is a possibility to create functions without the need of selecting subdivisions. These do their selecting themselves by using the name or type of the subdivisions, or are not related to subdivisions.

## Adding and removing XioFunctions and XioExtensions

To add and remove XioFunctions or XioExtensions, you will have to edit your installed XSUS.user.js script. For information on how to edit your installed userscripts, see the guides for your respective userscript add-on.

Your XSUS.user.js has a lot of require lines like this:

    // @require        https://raw.githubusercontent.com/XiozZe/XioScript/master/XSCL/SupplyXioStock.js

This line leads to a XioFunction, because we can see that the link refers to the map "XSCL", the map filled with XioFunctions. To remove this XioFunction, simply delete this line, and save your script. The button for this XioFunction will then disappear on reloading the unit list page.

Adding a XioFunction is just as easy. Browse the [[XSCL map|https://github.com/XiozZe/XioScript/tree/master/XSCL]], and select a XioFunction you want to know about. You will be directed to the page where you can see the source code. The description, that also will be shown as tooltip in the XioFunctionsMenu, will be on the fourth line. It's a bit difficult to read that way though, so copy the line and put it in your favorite text editor.

When you have decide to try the function out, press on "Raw". Copy the url and put in your XSUS.user.js. Add "// @require " and that should do the trick. Just to be sure, check if the line looks exactly the same as the others, save the name of script.

Installing a XioExtension works the same way. They are saved in the map [[XSEL map|https://github.com/XiozZe/XioScript/tree/master/XSEL]]

