Welcome to the Stronghold-Framework wiki!

##Basic layout

Stronghold uses a 12 column grid system to align elements to certain areas of the page and screen. This grid changes based on the width of the viewport and as such can be used to make responsive web page.
The main parts of the grid are:

.pod - The container/wrapper that you place all of your elements inside of. There are two kinds of pod: pod and fullPod. .fullPod fills the entire width of the page whilst .pod only fills 99% with a 5px margin on either side.

![pod layout](http://i.imgur.com/YGJOZDC.png)

.pod can be nested inside on either .fullPod or .pod

![nested pods](http://i.imgur.com/3AYC4gj.png)

**NOTE: Due to the percentage based grid system nesting too many times will result in very small elements.**

Inside of pod classes we have the next element in the grid system, the rows, which are there as a second container that automatically clears the next element. 
    <div class="fullPod">
        <div class="row">            
        </div>
    </div> 

Inside the rows is where we place out columns, called .riser in Stronghold. There are 12 columns in total with a 12-width rise using up 100% of it's container.
The basic class for a riser is ".riser-1" which will give you a 1-width rise. To get a larger rise you just have to exchange the number up to 12.

![riser guide](http://i.imgur.com/7svD2f2.png)

To make the risers responsive to screen size you must use the riser-sX, riser-mX and riser-lX classes. Each one relating to a different viewport. 

|class|Device|
|-----|------|
|riser-1   | Mobile Devices|
|riser-s1  | Tablet Devices|
|riser-m1  | smaller PCs|
|riser-l1  | larger PCs|

**Example usage**
If you wanted an element to show as 5 columns wide on large PCs but 12 columns on mobiles you would add two classes to the element:
    <div class="riser-12 riser-l5">
    </div>
The element will automatically change size when the viewport shrinks or grows.

risers can also be offset by however many columns up to the 12 limit but using the offset-X class. 

![riser offset](http://i.imgur.com/CO8zYgs.png)

##Utilities

There are a few utility classes that can be added to any element in order to make it follow a certain style. These are:

**.pull and .push**<br>
These classes will make any element they are added to pull to the left or push to the right by adding floats to them.

*Before .pull and .push*<br>
![before float](http://i.imgur.com/Are0Sl8.png)

*After .pull and .push*<br>
![after float](http://i.imgur.com/9IkKxPg.png)

**.full-width-element**<br>
This will make any element fit the width of it's parent element. The below riser-1 now fills the entire row it is occupying.
![full-width-element](http://i.imgur.com/tgfxilw.png)

**.no-bleed-element**<br>
All this class does is make sure that child elements do not leave the border of the parent by adding max-width 100%

**.round**<br>
Add this to any element and it will give it round corners using <br>
    border-radius: 4px

