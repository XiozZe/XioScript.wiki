# Your own XioFunctions

Is it really true that I can add my own XioFunctions? Yes that is true. But did you know that it is quite easy as well? You'll need a bit of javascript knowledge though. Our first XioFunction will be a function to set the supply of factories equal to the required amount.

## Settings for the Developer

First things first: set your XioScript in developer mode. No worries, it's not scary. Go to your XSUS.user.js and edit this line: 

    var developer = false;

What should we do with it? You guessed it right. Change false in true! Save it and go to Virtonomics. On most of the pages there should be a new button called "Show Map".

Now we want a place to develop our XioFunction script. Go to your documents in your computer, make a new textfile and save it as "MyXioFunction.js" Be sure you got that ".js" extension. If you are own Chrome, go to your extensions and check "Allow access to file URLs". In your XSUS.user.js, add a new @require line, with instead of a GitHub link, the path of your scripting file:

    // @require        file:///C:\Users\XiozZe\Documents\Virtonomics\MyOwnXioFunction.js

It is important to use the exact same syntax as given here. Now open your "MyOwnXioFunction.js" file with your favorite javascript editor. I am currently using NotePad++.

## Mapping

Before we are going to script, we want to know what this new "Show Map" button does. Press it. A green table and colorful overlays will show up on some pages, while on other page nothing happens. We call all the pages where the table does show up "Mapped". These are the pages XioScript can read and therefore you can use for your XioFunction. Over time new pages will be mapped, but this is a time consuming process, so it will take a while.

Why does a page has to be mapped? Your XioFunction needs to read the data on the page to be able to work with it. You cannot say to XioScript "Just use that number after the word 'required' and fill it in in that box on the right". We have to guide XioScript to the right values. Let's go to a factory with a product that requires at least two different materials. A factory for pastries for example. Go to the supply page and press the "Show Map" button. The table shows four "variables": "required", "stock", "parcel" and "avail". Hover your mouse over the green overlays on the page. Tooltips with these variable names will show up. The place where you put in the supply amount is called "parcel". In the table we will find the values XioScript return if we ask for the name of one of the variables at the top, in array. So if I ask for "parcel[1]" XioScript will return the second value of the supply inputs.

The overview has two colors: green and purple. Data that is green can only be read, and inputs that you can edit, as, well as buttons, have a purple border. So we can see: "required", "stock" and "avail" are data we can only read, but XioScript can change the value of "parcel".

If XioScript knows all this, then our function will be simple: we give XioScript the url for the supply page, ask him to return all the values of the variable named "required". Let him put it in the input called "parcel", and finally press on the edit button. And that's exactly what we are going to do.

## Scripting

We begin with a standard, empty XioFunction: 

    XSCL.push({
        row: "",
        name: "",
        description: "",
        code: function(){
    		
        }
    });

This is how every XioFunction starts. The "row" is the row wherein your XioFunction will be added. In this case we are create a function to set the supply of factories, so we call the row "Production". The "name" is the text displayed on the button within the XioFunctionMenu. "Required Supply" will do. The description is the text in the tooltip if you hover your mouse over the button. Let's change it in what we are trying to do. The script now looks like: 

    XSCL.push({
        row: "Production",
        name: "Required Supply",
        description: "For the selected subdivisions on the main page, set the supply equal to the amount they require.",
        code: function(){
		
        }
    });

The first thing we want our XioFunction to do is to read the unit list page to see which subdivisions are selected. We use the pre-made "xcMain()" function for that. This function accepts two arguments, but we don't need the second (Check the XioFunction API for details later). The first argument is an array of subdivision types. Open the unit list, press "Show Map", and search in the table for the name of your pastry. We see that the "subType" (subdivision type) of our pastry "workshop" is. So we want our function to run with workshops. We fill in "xcMain(["workshop"]);":

    XSCL.push({
        row: "Production",
        name: "Required Supply",
        description: "For the selected subdivisions on the main page, set the supply equal to the amount they require.",
        code: function(){
            
            console.log("Required Supply is running!");
            xcMain(["workshop"]);
            
        }
    });

We have also added a console.log() just so we can find it back later in the console.log (F12). If we would run this function, it will go through all selected subdivision and filter out the ones that do not have a subType "workshop". xcMain saves the ids of these functions in an array.

Where does he save them? In the "xvar" variable. The "xvar" variable is the variable where all data relating to the XioFunctions are saved. xcMain saves the list of ids under "xvar.main.xcId". With these ids, we can make urls: an example url would be "http://virtonomics.com/mary/main/unit/view/3865840/supply". Fortunately, our XioScript only needs "/mary/main/unit/view/3865840/supply", as you are not leaving Virtonomics anyway. So be able to get the data from all the different pages, we need to create a url for every page. If we look at the supply page of different subdivisions, we see that are all the same, except for the ids we have just saved! So we just need to know the name of the realm and the id and we can create the url. Good thing is, that we can always find the realm name under xvar.realm. It is already saved for you for these situations. All together, the link for the first selected subdivision will look like this:

    var link = xvar.realm + "/main/unit/view/" + xvar.main.xcId[0] + "/supply";

Now we now how to create the urls, let's get into the collection of data. We also have a build-in function for that, called "xcGet". This function accepts two arguments. The second one will be the url, as displayed above. The first one is the name where the data is saved. Just call it "supplyGet" for now. If we place this function in a for loop, we can receive the data from all the pages. Which brings us to this: 

    XSCL.push({
        row: "Production",
        name: "Required Supply",
        description: "For the selected subdivisions on the main page, set the supply equal to the amount they require.",
        code: function(){
            
            console.log("Required Supply is running!");
            xcMain(["workshop"]);
            
            for ( var i = 0; i < xvar.main.xcId.length; i++ ){
                xcGet( "supplyGet" , xvar.realm + "/main/unit/view/" + xvar.main.xcId[i] + "/supply" );       
            }
            
        }
    });

When we run this, the xcGet function will save all it's data in xvar.supplyGet. This is always an array: to get the data about the first page, go for xvar.supplyGet[0]. Further down are the variables we also found with the "Show Map" function (See "Mapping"). To get the value from the first supply amount input of the first page, we use xvar.supplyGet[0].parcel[0]. This way you can find all the values from the "Show Map" function.

We now want to fill in our data and send it back. We use the "xcPost" function for that, in a loop again. This one comes with four arguments. The first one is a name again, "supplyPost". Although nothing is saved with it, XioScript needs it to keep track of the function. The second argument is the full data from the corresponding xcGet function. Fill in xvar.supplyGet[i]. The third argument is tricky. This one is for letting XioScript now which inputs needs which values. It looks like this: \[[input1, replacement1], [input2, replacement2], [input3, replacement3], ...]. Our page only has one input we have to look out for, though: "parcel", so we fill in [[parcel, replacement1]\]. Our replacement is the required amount, so we just have the fill in the values of "required". Remember that "parcel" is an array, so the replacement also has to be an array. That's why we have to loop through all the "requireds" to create that array. We save it in a temporary array called "xvar.play.required". Save new, temporary variables always under xvar.play, then you know you do not accidentally interfer with other variables in the script. For the last argument, we need to know the name of the save/edit button. Check the "Show Map" button again and hover over the purple bordered edit button. It shows "edit": that's the name we need.

    XSCL.push({
        row: "Production",
        name: "Required Supply",
        description: "For the selected subdivisions on the main page, set the supply equal to the amount they require.",
        code: function(){
            
            console.log("Required Supply is running!");
            xcMain(["workshop"]);
            
            for ( var i = 0; i < xvar.main.xcId.length; i++ ){
                xcGet( "supplyGet" , xvar.realm + "/main/unit/view/" + xvar.main.xcId[i] + "/supply" );       
            }
            
            for ( var i = 0; i < xvar.main.xcId.length; i++ ){
                xvar.play.required = [];
                for ( var j = 0 < xvar.supplyGet[i].required.length; j++){
                    xvar.play.required.push( xvar.supplyGet[i].required[j] );
                }
                xcPost( "supplyPost" , xvar.supplyGet[i] , [["parcel", xvar.play.required]], "edit" );       
            }

        }
    });

It looks like we have all we need. But here comes the problem: while xcGet is waiting for the server to receive the pages, the script is already trying to execute xcPost! xcPost is trying to send data that hasn't arrived yet. We will have to wait till all server request from the xcGet are done, before moving on to the xcPost.

Of course we also have a way to do that. First we cut the script in pieces, and make a list of this pieces. Then we are going to throw a function in that executes and finishes piece by piece. This function is xcList(). The list where we have to add the pieces cut script to is called xlist, and is an array. Our final XioFunction looks like this:

    XSCL.push({
        row: "Production",
        name: "Required Supply",
        description: "For the selected subdivisions on the main page, set the supply equal to the amount they require.",
        code: function(){
            
            console.log("Required Supply is running!");
            xcMain(["workshop"]);
            
            xlist.push(function(){
                for ( var i = 0; i < xvar.main.xcId.length; i++ ){
                    xcGet( "supplyGet" , xvar.realm + "/main/unit/view/" + xvar.main.xcId[i] + "/supply" );       
                }
            }
            

            xlist.push(function(){
                for ( var i = 0; i < xvar.main.xcId.length; i++ ){
                    xvar.play.required = [];
                    for ( var j = 0 < xvar.supplyGet[i].required.length; j++){
                        xvar.play.required.push( xvar.supplyGet[i].required[j] );
                    }
                    xcPost( "supplyPost" , xvar.supplyGet[i] , [["parcel", xvar.play.required]], "edit" );       
                }
            }

            xcList();

        }
    });

## Finishing touch

Good and well that you have been able to create your own XioFunction, but isn't it a bit greedy not to share them? Create a GitHub account, and [[pull a request|https://help.github.com/articles/using-pull-requests/]] with your new XioFunction! Then I can add them to the library so everyone can find them.