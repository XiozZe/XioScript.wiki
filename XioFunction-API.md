#XioFunction API

Here you can look up all the functions and variables you can use in your own XioFunction or XioExtensions. Note that although certain kind of functions only have uses in XioFunctions and others in XioExtensions, all functions are available for both types.

### xvar

xvar: JSON object

Every time you run a function, xvar is emptied, and given two items: first the name of the realm you are on, saved in xvar.realm, and second and empty object you can play around with: saved under xvar.play. This is a possible starting point:

    xvar = {
        realm : "mary",
        play : {}
    };

When a XioFunction starts, it will send the xvar to the console.log. The console log will show the state and contents of xvar at the moment you open xvar.

### xlist

xlist: object

xlist is an array with pieces of function to be processed by xcList(). It starts empty.

### xcMain

xcMain: function

    xcMain(typeArray, filter);

xcMain is a function used by XioFunction, and it does the same thing xcGet does but then with the unit list page. It also uses data directly from the open page, therefore is does not make a call to the server. That's why xcMain does not have to be in the xlist. All data is stored in xvar.main.

After mapping the values of the unit list, it goes through the subdivision type of the selected subdivision to see if they match one of the elements in the typeArray. If it does, the id will be saved in xvar.main.xcId. In addition to selecting on subTypes, is it also possible to select on subNames using the filter argument. If filter is true, then it will save the id, and if filter is false, it will discard the id. See below:

    xcMain(["shop"], function(name){
        return name.indexOf("NoXio") === -1;
    });

Only if the subName does not contain "NoXio", it will save the id in xvar.main.xcId.

### xcHere

xcHere: function

    xcHere();

xcHere looks a lot like xcMain, but this one is for XioExtensions. It also uses data directly from the open page, and not making a call to the server. The data is stored in xvar.here.

### xc$

xc$: function

    xc$(varName);

xc$() returns a jQuery object, just like $() would do. It looks up the varName in the XSML, and uses the path to create a jQuery object. It is useful for adding html or editing the style.

### xcUser

xcUser: function

    xcUser(text, varName)

xcUser is a function that should be placed within the xlist, although it does not call to the server, it calls to you. When running the function, you will receive a dialog box where you will have to fill in a variable. Argument "text" is a string that shows you the message/description the dialog will give you. The Argument varName shows where it will save the variable: in xvar.play[varName]. Example:

    xcUser("Give me your name!", "yourName")

If you fill in: XiozZe, you can find the string "XiozZe" in xvar.play.yourName.

Regarding xcList: xcList will wait until you have filled in the variable before moving on to the next code block.

### xcGet

xcGet: function

    xcGet(name, url);

xcGet will retrieve data about the page of the url from the server. Then it will save the variables specified by the map, for that see the "Show Map" button on the page of the url. Argument name will determine under which name the data will be saved. xvar[name] is always an array, even if only one url is called:

    xcGet("storeGet", url);

This xcGet will save the data of the page in xvar.storeGet[0]. A possible variable location on the page would be xvar.storeGet[0].variable[2]. xvar.storeGet[0].variable is always an array, even if there was only one on the page.

### xcPost

xcPost: function

    xcPost(name, get, inputs, save);

xcPost will send data to the server. It does not save anything under the name argument like xcGet does, but it is used in the console.log to keep you up to date. The get argument is meant for the name of the xcGet function of the page it has to send, so it can get the url and the document html from there. For the inputs you will have to fill in an array with inputs, with each element an array of two elements, the first one the name of the input and the second one the replacement, also an array. It looks like this: \[[input1, replacement1], [input2, replacement2], [input3, replacement3], ...\], with replacement3 an array with the same length as there are inputs. Argument save is the name of the submit button, check the "Show Map" button for that. An example for a trade hall page of a store would be:

    xcPost("tradePost", xvar.tradeGet[3], [["priceSale", [25, 15, 10, 20]]], "setprice");

### xcList

xcList: function

    xcList();

xcList takes the first element out of the xlist array. This element has to be a function. It executes this function and the rest of the array moves one place up: this second will become first, the third becomes second, etc. When the function is complete and all server calls (xcGet and xcPost) are return, it takes the first element again to do the same until there are no elements in xlist anymore.

Whether a XioFunction or XioExtension actually uses the xlist or not, the piece of code should always end with xcList(), as it contains the tools to round the XioFunction/Extension up.