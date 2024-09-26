Welcome to the upmt documentation wiki!

Do not hesitate to contact us if anything in this doc needs improvement. You can also report bugs and ask for features [here](https://github.com/upmt/upmt/issues), and dicuss on the [forums](https://github.com/upmt/upmt/discussions). 

Please bear in mind that the current tool is in an early development phase, and that the documentation may change with modifications in the tool. Laster stable version is [here](https://upmt.github.io/upmt/)

### Welcome page
​
This page mainly gives you access to your projects. A project is a set of transcriptions of micro-phenomenology interviews, their respective specific descriptions, and the generic models that are associated.

When you open the page there are two example projects: the basic example (simple example from [this article](https://clairepetitmengin.fr/onewebmedia/PCS%20-%20Analysis.pdf)) and the RUPTUR example (4 interviews and more complex description). You can play with and modify these projects as you wish, they will be reloaded in their initial state when you relaunch the tool.

The other projects are the projects you have created. You can create them by using the + button and creating a new projet or by opening an existing .upmt file.

WARNING: for the moment being, your projects are NOT saved automatically, you MUST save them in a file (SAVE) and reload (+) when you relaunch the tool, to continue working on them.

When you open a project, the main interface of upmt launches.

ICI

## What is a description of an experience?
​
A description is composed of a hierarchical sequence of "moments" (center panel).
Moments are organized horizontally (meaning that a moment occurs after/before another one), or vertically (meaning that a moment is a sub-moment of its upper moment).
A moment is further described by categories taken from the schema (left pane), in which you can add values to the category's properties. For example, one category could be "Bodily feeling", and have a property called "temperature" which could take "hot" or "cold" as values. Descriptemes (ie. text excerpts) are used to justify both the moments and their properties' values. You can use several descriptemes for the same moment, category, or the same property. Before describing an experience, you can highlight with different colors any part of the transcription.

## Discovering uPMT
​
At launch, you can choose:
* to **"Open a selected project”** after you selected a project from the list of recent projects. An example project is available to help you discover the software.
* to **“Open a project from a file”** by selecting a file with the .upmt extension.
* or to **“Create a new Project”**. When creating a new project you can select an example hierarchy with existing categories and properties.
​
Once you've worked on a project (made a save), this one will be opened automatically at the next software launch.


As you should now see, uPMT is divided in differents sections.

![uPMT software sections](./img/User-Guide/uPMT_sections.png)

*   **1 : Schema Tree** : This section contains the information required to modelize the interviews. It includes categories and properties. They can be organized like files in folders. These elements are used to describe moments in a synchronous way by drag and dropping. You can also drag a moment from the modelisation to create a moment type, it will also appears in the Toolbox panel (section 3).

*   **2 : Interviews panel** : In this section you can find a list of interviews. Theses interviews belong to the project. You can, from there create or switch between interviews.
    
*   **3 : Toolbox panel** : From this panel, you can create a new moment by dragging "New Moment" in the modelisation space (section 4). Moreover, you can drag moments from the modelisation space to this panel to create moment types. 

*   **4 : Modelisation space** : The modeling of the selected interview appears here. A huge majority of the elements contained in this section can be moved/reordered by drag and dropping. See further in this guide for more details.

* **5 : Interview text area** : Find here the selected interview's text. Some annoting tools are available. You can use them to highlight the text's important parts. 4 colors can be used. You will also find details about the descriptemes that are used in the modeling (underscored characters). From this section, you can drag and drop selected excerpts to use them as descriptemes in the modelisation space (section 4).

​
### How to model an experience described in a transcription?
​
The following part assumes you've opened/created a project and are ready to start. The first step is to create a new interview.
​
* **to create a new interview**: give some metadata and a .txt file containing a transcription of an interview (make sure the file is UTF8 encoded). You can also copy/paste or write the interview directly in a text area.
​
* **to edit an interview's metadata**: in the bottom-left space, hover the interview in question, and click on the three dots that appear. You can then click on "Edit".
​
* **to highlight (annotate) a transcription excerpt** : use the annotation tools above the text. For the moment, only some colors can be selected.
​
* **to remove or modify a highlight (annotation)**: right click on the annotation. A menu opens and will let you remove or change the color.
​
Two empty moments should also be now available in the modelisation space (center pane).
​
* **to name or rename a moment**: double click on the text in the upper part, and type the name of the moment. If you type the “space” character a list of all moments’ names will appear, from which you can choose. If you type a few characters the proposed names will contain those. Another way to do it is to click on the moment's three dots icon and click on rename.
​
* **to create a new moment**, you have multiple possibilities all based on drag and drop. The drop areas are on the left, the right, or under an existing moment. If no moments are created, a drop can be performed in the whole modelisation space. You can create a new moment by drag and drop with one of the following elements :
​
    * The "New Moment" in the upper pane. This will create an empty moment.
    * An excerpt selected with the selection tool from the transcription in the right pane.
    * An existing category from the left pane.

* **to merge two moment**, you can drag and drop one moment in an other. All descriptems of the dragged moment will be added into the second moment. Categories will also be added if they are not in the second moment. If they are in it, they will be replaced. 

* **to create a moment type**, you have two possibilities based on drag and drop. The drop areas are on the Schema Tree or on the Toolbox panel. You can create a new moment type by dragging and dropping a moment from the modelisation space to one of these two specifics areas. 

    * A moment type is based on a moment. It contains the same categories and the same properties of the original moment without any values. You can use this moment type in the differents interviews of your project.

* **to reorder moments**, you can drag and drop any moment in any other available position. That is to say, next to or under an existing moment. Make sure you grab the moment from his title to avoid grabbing an element contained inside it.
​
* **to delete a moment or category**: click on the element's three-dot icon and then click on "remove".
​
* **to further describe a moment**: drag and drop a category from the left pane into it, and give values to its properties if needed. Using the “space” character will trigger a list with all the values for those properties. Typing a few characters will display a reduced list. 
​
* **to add a descripteme** (transcription excerpt) to a moment, category or property: select the selection tool and drag and drop the selected excerpt into a moment, a category, or a property.
​
* **to undo/redo any action**: type Ctrl+Z/Y if you're working on a Windows platform, and Cmd+Z/Y if it's Mac OS or select one of the options of the "Edit" menu.
​
* **to save the project** : use the keyboard shortcut Ctrl+S ( if Windows) or Cmd+S (if Mac OS). You can also select the "Save project" option in the "File" menu. If you need to save a project into another directory, you can select the "Save project as" option in the same menu.
​
* **exporting the project in CSV format**: click on the "File" tab and select "Export the project".
​
### How to create a schema adapted to your description needs?

* Add or modify Folders, Moment types, Categories, and Properties in the left pane.
​
* You can move a category, a moment type or a folder from one folder to another.
​
* You can reorganize the left pane elements as you wish by dragging and dropping them elsewhere. To automatically scroll while dragging and dropping make sure to place the cursor in the spaces above or underneath the tree structure.
​
* All the interviews (e.g. descriptions) in a project will use the same schema, allowing for comparison between them. 
​
* Use available statistics displayed on each category or property to know if they are useful for the modelisation.
    * A category used 1 time means that it is contained in a moment.
    * A property filled 1 time means that the property value has been filled 1 time. If the category is used 10 times, then this property is maybe not so important.
