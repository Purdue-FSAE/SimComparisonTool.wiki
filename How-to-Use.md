# Installing Sim Comparison Tool
* Unzip the zip file and double click on installer.bat
    * Installation is pretty much instant
* content folder and installer.bat are no longer required after installation

# Opening Sim Comparison Tool
* Make sure you have openjdk version 18 installed
* Double click on the jar file to run the app.
* If it doesn't work \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 1. Make sure Java is in system environment variable. Google if you don't know how to do that \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 2. Navigate command prompt to the location of the jar file \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; 3. Run command _java -jar SimComparisonTool.jar_\
Note that it can be slow to open the app, since JFileChooser is being initialized at this stage, and JFileChooser can be exceedingly slow.

# Using Sim Comparison Tool
## Sim Display Panes
The top two panes are sim display panes. Their job is to display the results of post proc'ed sim results. The two panes can display scenes from 2 different sims (this is the intended use of the Sim Comparison Tool), but they will also display the same scene, displayer, and view combination. Note that Sim Comparison Tool is only compatible with results post proc'ed by fsaeSTAR V6.1 or later. \
\
To open sims, click on one of the top two panes. The border of the pane you click should turn green. Click on the same pane once again will pull up a file chooser. From which you need to choose the folder that contains the results of your sim. In other words, you should only choose the folders that contain subfolders of 2D scenes and 3D scenes.\
\
You can use the menu the scroll through positions, but you can also use the left and right arrow keys on your keyboard.

## Difference pane
Once you opened up two different sims. You can double click on the bottom left pane. The two pictures displayed by sim display panes will be converted to a custom grayscale based the colormap we use in CFD (as of now, only the low accuracy mode is available for the conversion process). The difference in grayscale pictures are obtained and displayed. If the left picture is "redder" than the right picture, the difference will appear brighter.\
\
You can turn on/off auto update in the menu bar. Auto update is not recommended because it makes scrolling through pictures much slower.
### What do you mean by low accuracy mode?
The way that grayscale conversion works is through a nasty, non-linear equation I worked out. I tried to make it as linear as I could, but it is still non-linear. Therefore, some differences are exaggerated and others appear a little muted.
### Where is high accuracy mode?
I am working on high accuracy mode, which will directly match the RGB values in the picture with our colormap. I suspect this process will be much slower, but it will be 100% accurate.

## Overlay pane
Overlay pane shows a semi-transparent picture from the right sim display pane on top of the picture shown in the left sim display pane. And the transparency can be adjusted in the menu.\
\
Just like the difference pane, you can turn on/off auto update. Although it is a lot faster to render this picture than the difference pane, it is still not recommended to turn auto update on.
