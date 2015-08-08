### Your own XioFunctions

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

Why does a page has to be mapped? Your XioFunction needs to read the data on the page to be able to work with it. You cannot say to XioScript "Just use that number after the word 'required' and fill it in in that box on the right". We have to guide XioScript to the right values. Let's go to a factory with a product that requires at least two different materials. A factory for pastries for example. Go to the supply page and press the "Show Map" button. The table shows four "variables": required, stock, parcel and avail. Hover your mouse over the green overlays on the page. Tooltips with these variable names will show up. The place where you put in the supply amount is called "parcel". In the table we will find the values XioScript return if we ask for the name of one of the variables at the top, in array. So if I ask for "parcel[1]" XioScript will return the second value of the supply inputs.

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

The first thing we want our XioFunction to do is to read the unit list page to see which subdivisions are selected. We use the pre-made "xcMain()" function for that. This function accepts two arguments. The first argument is an array of subdivision types. Open the unit list, press "Show Map", and search in the table for the name of your pastry. We see that the "subType" (subdivision type) of our pastry "workshop" is. So we want our function to run with workshops. We fill in "xcMain(["workshop"]);":

    XSCL.push({
        row: "Production",
        name: "Required Supply",
        description: "For the selected subdivisions on the main page, set the supply equal to the amount they require.",
        code: function(){
            
            console.log("Required Supply is running!");
            xcMain(["workshop"]);
            
        }
    });