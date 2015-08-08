# XioDictionary

Here you can look up the meanings of words relation to the XioScript

### Developer Mode

When you are not in developer mode, you can only access the [["XioFunctions"|XioDictionary#XioFunction]]-button. When developer mode is on, you also have [["Show Map"|XioDictionary#Show-Map]]-buttons spread out over the place. Change to developer mode by editing the [[XSUS.user.js|XioDictionary#XSUS]].

### Subdivision Type

Every subdivision in Virtonomics has a certain type. This type is defined by the image on the unit list. For example, all factories have the type 'workshop', hairdressing salons have the type 'hairdressing', stores have the type 'shop', etc.

### Show Map

### XioFunction

A XioFunction is a small function that is able to collect data, change values, etc. Every XioFunction has it's own button in the [[XioFunctionsMenu|XioDictionary#XioFunctionsMenu]]. All XioFunctions work independent from each other, but they all need the [XSCF](#XSCF)[[XSCF|XioDictionary#XSCF]] and the [[XSML|XioDictionary#XSML]].

### XioFunctionsMenu

The XioFunctionsMenu is the menu on the unit list that shows itself when you press the [["XioFunctions"|XioDictionary#XioFunction]]-button. You can close it again by pressing the X in the top right corner. 

### XSCF

The XSCF (XioScriptCoreFunctions) is the script that manages the core mechanics behind the [[XioFunctions|XioDictionary#XioFunction]]. It also contains the foundation of the [[XioFunctionsMenu|XioDictionary#XioFunctionsMenu]]. 

### XSML

The XSML (XioScriptMapLibrary) is the script the contains all the data about extracting values from the Virtonomics pages. For every value of every page, the name, the html-path, the editing tools and some other useful data is saved. The Show Map-button essentially shows the data saved in the XSML script.

### XSUS

The XSUS (XioScript UserScript) is the userscript you have installed in your browser. It has the links to all required libraries for the XioScript to function. You can also switch to Developer Mode here by setting the developer variable to true or false.

    var developer = false;