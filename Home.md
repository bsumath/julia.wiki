|                                                             |                             |                                                             |
|-------------------------------------------------------------|-----------------------------|-------------------------------------------------------------|
| <img src="SierpTriangleCrop.jpg" width="111" height="94" /> | **LAUNCH PAGE FOR JULIA 2.1 
                                                               FRACTAL DRAWING PROGRAM**    | <img src="FractalCrossCrop.jpg" width="104" height="102" /> |

Welcome to the launch page for the Julia fractal drawing program first developed by Team Motivity and Rich Stankewitz of Ball State University, and then further developed by Wendy Conatser, Sida Qiu, and Ben Dean. This program is a specialized tool for the study of various dynamical systems.

The program JULIA is designed to draw ([[for allowable map types|AllowableMaps]]) the following types of sets in the complex plane:

1.  [[Julia sets of a function|JuliaSetDescription]].
     
2.  [[Julia sets of rational semigroups|JuliaSetDescription]].
     
3.  [[Attractor sets of an Iterated Function System (IFS)|AttractorSetDescription]].
     
4.  [Iterates of a seed value](https://github.com/bsumath/julia/wiki/AttractorSetDescription#iterates_of_a_seed_value) under any of the [[allowable map types|AllowableMaps]].
     
5.  [[Postcritical sets|PostCriticalSet]] (of finite order) of any function or semigroup of the [[allowable map types|AllowableMaps]].
     
6.  [Forward](https://github.com/bsumath/julia/wiki/JuliaHelp#forward_image_button) and [Inverse](https://github.com/bsumath/julia/wiki/JuliaHelp#inverse_image_(random/full)%20BUTTON) images (using any of the [[allowable map types|AllowableMaps]]) of the above sets or any [[sets imported into Julia|ModifySessionFiles]].

Note:
-----

Additions and improvements are constantly being added and so changes will continue to occur.  If you ever have questions, comments or suggestions, please feel free to contact [Rich Stankewitz](mailto:rstankewitz@bsu.edu). Help files which describe the features and how to use them are currently available [[here|JuliaHelp]].

Installation Information
========================

Julia is installed and upgraded using Java Web Start. Java Web Start is automatically included with Java 1.4 and higher versions. When you click the launch link below, Java Web Start will automatically insure that you have the correct version of Java to run the program. Then it will download and run the program and all files associated with it. If the program requires a different version of Java than you are currently running, the new version will be downloaded and used for Julia only. It will not affect your regularly running version of Java.

You will be asked whether you trust the publisher of the software before it is run.

After the program has been installed and run once, it can be accessed either on or off-line through the Java Application Cache Viewer. Accessing the cache viewer on Windows XP is a bit tricky. Go to Start, ControlPanel, Java. On the General tab, under Temporary Internet Files, click on "View..." to access the cache viewer.

<img src="JavaControlPanel.png" width="440" height="497" />

Note:
-----

The Java Temporary Internet Files are separate from your system's regular Temporary Internet Files. If you clear your system's Temporary Internet Files through, for example, Disk Cleanup, it will not affect Julia or other Web Start programs.

The cache viewer looks like this:

<img src="CacheViewer.png" width="720" height="360" />

Select a program in the cache viewer and the control buttons become active.

<img src="CacheViewerControls.png" width="272" height="95" />

From these buttons you can run the program either on or off-line, create a shortcut to the program, or uninstall the program. (To run the program off-line, press and hold the run button and two options will appear: run online or off-line. Select run off-line to run the program when there is no internet connection.)

Upgrading
=========

Whenever the program is run while your system is connected to the internet, Java Web Start will automatically check to insure you have the most current version of the program. If a newer version is available, the new version will be run instead of the old version. To be notified when new versions are available and what their features and changes are send a request to [Rich Stankewitz](mailto:rstankewitz@bsu.edu) to be added to the Julia mailing list.

Installation Link and Code
==========================

[Launch Julia 2.1](http://julia.googlecode.com/files/julia-2.1_(stable).jnlp) - Due to a change in Java we have had to adapt Julia 2.0 to Julia 2.1.  Using Java 6, the file from the link installs and then runs fine.  However, with Java 7 some people are finding that they need to adjust the security level to "medium" within Java. After running Julia 2.1, you can then return this setting back to a higher level if you wish.  <span class="style1">Also, a bug has recently developed when saving images, but there is a workaround until this gets fixed in the code.  When you click on the "save image" button a dialogue box opens up asking you for a name and location.  Before you enter that in, you must move that dialog box away from the window showing the picture.   Then when you save the picture it will look like you want.  Otherwise you will get a picture of the dialog box on top of the picture you wanted. </span>
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Code available at <http://code.google.com/p/julia/>.  You can also Download and Install the old Julia 1.0 version by clicking [here](http://julia.googlecode.com/files/julia1.0_(stable).jnlp). 

General Program Features
========================

The Julia interface looks like this: <img src="Julia.jpg" width="896" height="646" />

The left hand panel contains input functions of one of 5 types: complex linear, complex cubic, complex Mobius, complex quadratic, or real affline linear. Add a new function to the input functions list using the Add a function button.

<img src="AddFunction.png" width="347" height="138" />

To produce output sets for viewing in the center graph, select one or more input functions (Control+click selects multiple functions) and hit the one of the buttons in the "Create Set" section. You may create Julia and Attractor sets using either the Random method or the Full method.

Output will appear in the center graph and the sets of points produced are listed down the right hand side of the program.

Help
----

Help files which describe in details the features and how to use them are currently available [[here|JuliaHelp]].

Maintenence
-----------

Version 2.0

Items to be added in the future:

-   Expand the list of allowable map types (see [[AllowableMaps.htm|AllowableMaps-2]]).
-   Allow parameters to be used when defining functions so that when the parameter value changes, so do all the corresponding maps.
-   Create Input Functions which are compositions of different allowable maps.
-   For Random methods allow the probabilities to be set by the user (right now these probabilities are all uniform).

If you encounter an error that is not listed here, or wish to make a suggestion for improvement, please email [Rich Stankewitz](mailto:rstankewitz@bsu.edu).

Credits
-------

Julia 1.0 was first developed by Team Motivity and Rich Stankewitz of Ball State University and then further developed into Julia 2.0 by Wendy Conatser, Sida Qiu, and Ben Dean.

[Team Motivity]() (a group of undergraduate students at Ball State University) consisted of:

-   Wendy Conatser
-   Trey Butz
-   Yun Li
-   Kristopher Hart

Softpedia labs product certification
------------------------------------

"Julia" has been tested in the Softpedia labs using several industry-leading security solutions and found to be completely clean of adware/spyware components. We are impressed with the quality of your product and encourage you to keep these high standards in the future.  More information about this product's certification and the award is available on this page:[  http://mac.softpedia.com/progClean/Julia-Clean-69552.html](http://mac.softpedia.com/progClean/Julia-Clean-69552.html)

Questions and Comments
----------------------

Questions and comments are welcome and should be sent to [Rich Stankewitz](mailto:rstankewitz@bsu.edu). Please include the word "Julia" in the subject line of any correspondence.
