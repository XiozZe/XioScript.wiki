### Your own XioFunctions

Is it really true that I can add my own XioFunctions? Yes that is true. But did you know that it is quite easy as well? You'll need a bit of javascript knowledge though. Our first XioFunction will be a function to set the supply of factories equal to the required amount.

## Settings for the Developer

First things first: set your XioScript in developer mode. No worries, it's not scary. Go to your XSUS.user.js and edit this line: 

    var developer = false;

What should we do with it? You guessed it right. Change false in true! Save it and go to Virtonomics. On most of the pages there should be a new button called "Show Map".

## Mapping

Of course we want to know what this button does. Press it. A green table and colorful overlays will show up on some pages, while on other page nothing happens. We call all the pages where the table does show up "Mapped". These are the pages XioScript can read and therefore you can use for your XioFunction. Over time new pages will be mapped, but this is a time consuming process, so it will take a while.

Let's take a deeper look at the table and the overlay. Go to a factory with a product that requires at least two different materials. A factory for pastries for example. Go to the supply page and press the "Show Map" button. The table shows four "variables": required, stock, parcel and avail. Hover your mouse over the green overlays on the page. Tooltips with these variable names will show up. The place where you put in the supply amount is called "parcel". 

In the table we find the rows [0], [1], and [2].