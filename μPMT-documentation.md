Welcome!

Do not hesitate to contact us if anything in this doc needs improvement. You can also report bugs and ask for features [here](https://github.com/upmt/upmt/issues), and dicuss on the [forums](https://github.com/upmt/upmt/discussions). 

Please bear in mind that the current tool is in an early development phase, and that the documentation may change with modifications in the tool. Laster stable version is [here](https://upmt.github.io/upmt/). The application is downloaded from the web each time you access it, and runs on your computer, in your browser.

# Home page
​
This page opens when you launch the application. It mainly gives you access to your projects. A project is a set of transcriptions of micro-phenomenology interviews, their respective specific descriptions, and the generic models that are associated.

When you open the page there is one example project, extended from the simple modeling example proposed in [this article](https://clairepetitmengin.fr/onewebmedia/PCS%20-%20Analysis.pdf)). You can play with and modify this example project as you wish, it will always be reloaded in its initial state when you relaunch the tool.

The other projects are the projects you have created. You can create them by using the + button and creating a new projet or by opening an existing .upmt file.

Any project you have created is saved in the permanent storage place of your web browser. This means than the data never leaver your computer. When you use the "Save" command, the current state of the project is versioned and stored, and you can access it again the next time you open uPMT in your browser. To save the data in a file on your hard drive, you need to use the "Download" command, which will create a .upmt file that you can then for example exchange with colleagues, store in an archive, or open with another browser.

IMPORTANT: for the moment being, their is no auto-save feature in the tool, meaning you NEED to save the project each time you feel the need, by using the various SAVE buttons or links.

When you open a project, the main interface of μPMT launches.

# What is a description of an episode of lived experience?
​
A description is composed of a hierarchical sequence of "moments" (center panel).
Moments are organized horizontally (meaning that a moment occurs after/before another one), or vertically (meaning that a moment is a sub-moment of its upper moment).
A moment is further described by specific synchronic categories related to the generic synchronic category model (left pane). These categories can be organized in on or several hierarchies. For example, one specific synchronic category could be "Bodily feeling", and be in agregation relation with a category called "temperature", which could then be specialized in a "Hot" category, along a 3-levels hiearchy. 

Descriptems (ie. text excerpts from the interview) are used to justify the existence of the moments and the specific synchronic categories. You can use several descriptems for any moment or specific category. 

Before modeling the experience described in the transcription of a micro-phenomenological interview, you can highlight any part of the transcription with different colors, helping you decide which parts of the text may be later usedx@ as descriptems.

# Discovering μPMT
​
μPMT is divided in differents sections.

*  The **Model panel** (left) contains the information required to model the interviews. It includes categories and properties. Like files, categories can be organized in folders. These elements are used for synchronous description of moments. Drag a category on a moment's name to instantiate it.

*  The **Interview panel** (left)  contains a list of all the interviews of the project. Clicking on an interview opens it on the center panel. New interviews can be added from here.
    
*  The **Toolbox panel** (top) contains useful tools to create a specific analysis of an interview. For instance, you can create a new moment by dragging "New Moment" in the modelisation space.

*  The **Modeling space** (center) is where the model is created as a organization of moments and instances of categories. A majority of the elements contained in this section can be moved/reordered by drag and dropping. 

* The **Interview text area** (right) mainly contains the selected interview's text. Some annoting tools are available that allow to color the text's important parts. It is possible to drag and drop selected excerpts into the modeling space to create moments or categories, or further describe existing elements. Right click on a position in the texte gives access to the descriptems it belongs to and the elements they are used to justify. 
​
# How to model the lived experience described in a transcription?
​
The following part assumes you've opened/created a project and are ready to start. The first step is to create a new interview.
​
* **to create a new interview**: give some metadata (name/id of the interviewee, possibly a date) and either
** provide a file containing a transcription of an interview 
** or directly paste the text of the interview. Warning: You can still modify here, but it will not be possible later.
​
* **to edit an interview's metadata**: TODO.
​
* **to highlight (annotate) a transcription excerpt**: use the annotation tools above the text. 
​
* **to remove or modify a highlight (annotation)**: TODO.
​
Two empty moments should also be available in the modeling space.
​
* **to rename a moment**: click on the text in the upper part, and type the new name of the moment. Another way to do it is to click on the moment's menu (three dots icon) and click on rename.
​
* **to create a new moment**, you have multiple possibilities all based on drag and drop. The drop areas are on the left, the right, or under an existing moment. If no moments are created, a drop can be performed in the whole modelisation space. You can create a new moment by drag and drop with one of the following elements :
​
    * The "New Moment" in the upper pane. This will create an empty moment.
    * An excerpt from the transcription in the right panel. This will create an empty moment with this text as a descriptem.
    * An existing category from the left pane. This will create an moment with an instance of this category.

* **to merge two moment**, you can drag and drop one moment in an other. All descriptems of the dragged moment will be added into the second moment. Categories will also be added. CHECK

* **to reorder moments**, you can drag and drop any moment in any other available position. Drag it from its icon, ans drop it next to or under an existing moment. 
​
* **to delete a moment or category**: click on the element's menu (three-dot icon) and then click on "remove".
​
* **to further describe a moment**: drag and drop a category from the left pane into it, add descriptems and give values to its properties if needed.  
​
* **to add a descriptem** (transcription excerpt) to a moment, category or property: select the selection tool and drag and drop the selected excerpt into a moment, a category, or a property.
​
* **to undo/redo any action**: with keyboard and menu TODO
​
* **to save the project**: TODO

* **to close a project**: get to the Home page from the top left menu.
​
* **exporting the project**: from the Home page, use the save button of the project.
​
# How to create a model adapted to your description needs?

* Add or modify Folders, Categories, and Properties in the model pane.
​
* You can move a category or a folder from one folder to another.
​
* All the interviews (e.g. descriptions) in a project will use the same model, allowing for comparison between them. 
​
* There are statistics displayed for each category to know if they are useful for the modelisation. Eg. 2 / 5 means that the category is used 5 times in total, and 2 times in the current interview

* It is possible to access the instances of a categorie by clicking on its number of use.

