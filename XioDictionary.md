# XioDictionary

Here you can look up the meanings of words related to the XioScript

### Developer Mode

When you are not in developer mode, you can only access the "XioFunctions"-button. When developer mode is on, you also have "Show Map"-buttons spread out over the place. Change to developer mode by editing the XSUS.user.js.

### Subdivision Type

Every subdivision in Virtonomics has a certain type. This type is defined by the image on the unit list. For example, all factories have the type 'workshop', hairdressing salons have the type 'hairdressing', stores have the type 'shop', etc.

### XioExtension

A XioExtension is a small function that is able to do the same as a XioFunction. The biggest difference is that a XioExtension automatically fires itself when you browse to the pages specified in the script. You can toggle a XioExtension on and off in the XioFunctionsMenu.
### XioFunction

A XioFunction is a small function that is able to collect data, change values, etc. Every XioFunction has it's own button in the XioFunctionsMenu. All XioFunctions work independent from each other, but they all need the XSCF and the XSML.

### XioFunctionsMenu

The XioFunctionsMenu is the menu on the unit list that shows itself when you press the "XioFunctions"-button. You can close it again by pressing the X in the top right corner. It contains XioExtensions and XioFunctions.

### XSCF

The XSCF (XioScriptCoreFunctions) is the script that manages the core mechanics behind the XioFunctions. It also contains the foundation of the XioFunctionsMenu. 

### XSCL

The XSCL (XioScriptCodeLibrary) is a map on this github that contains scripts with XioFunctions.

### XSEL

The XSEL (XioScriptExtensionLibrary) is a map on this github that contains scripts with XioExtensions.

### XSML

The XSML (XioScriptMapLibrary) is the script the contains all the data about extracting values from the Virtonomics pages. For every value of every page, the name, the html-path, the editing tools and some other useful data is saved. The Show Map-button essentially shows the data saved in the XSML script.

### XSUS

The XSUS (XioScript UserScript) is the userscript you have installed in your browser. It has the links to all required libraries for the XioScript to function. You can also switch to Developer Mode here by setting the developer variable to true or false.

    var developer = false;