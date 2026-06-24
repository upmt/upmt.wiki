Welcome!

Do not hesitate to contact us if anything in this doc needs improvement. You can also report bugs and ask for features [here](https://github.com/upmt/upmt/issues), and dicuss on the [forums](https://github.com/upmt/upmt/discussions). You can have more info on the project in the [about section](https://github.com/upmt/upmt/wiki/About-%CE%BCPMT).  

Please bear in mind that the current tool is in an early development phase, and that the documentation may change with modifications in the tool. Latest stable version is [here](https://upmt.github.io/upmt/). The application is downloaded from the web each time you access it, and runs on your computer, in your browser. The data stays on your computer.

# Home page
​
This page opens when you launch the application. It mainly gives you access to your projects. A project is a set of transcriptions of micro-phenomenology interviews, their respective specific descriptions, and the generic models that are associated.

When you open the page there is one example project, extended from the simple modeling example proposed in [this article](https://clairepetitmengin.fr/onewebmedia/PCS%20-%20Analysis.pdf). You can play with and modify this example project as you wish, it will always be reloaded in its initial state when you relaunch the tool.

The other projects are the projects you have created. You can create them by using the + button and creating a new projet or by opening an existing .upmt file.

Any project you have created is saved in the permanent storage place of your web browser. This means than the data never leaver your computer. When you use the "Save" command, the current state of the project is versioned and stored, and you can access it again the next time you open uPMT in your browser. To save the data in a file on your hard drive, you need to use the "Download" command, which will create a .upmt file that you can then for example exchange with colleagues, store in an archive, or open with another browser.

IMPORTANT: for the moment being, their is no auto-save feature in the tool, meaning you NEED to save the project each time you feel the need, by using the various SAVE buttons, or the keyboard shortcut CTRL-S.

When you open a project, the main interface of μPMT launches. From there you can access the Home page by clicking on the top-left Home icon.

# What is a description of an episode of lived experience?
​
A description is composed of a hierarchical sequence of "moments" (center panel).
Moments are organized horizontally (meaning that a moment occurs after/before another one), or vertically (meaning that a moment is a sub-moment of its upper moment).
A moment is further described by specific synchronic categories related to the generic synchronic category model (left pane). These categories can be organized in on or several hierarchies. For example, one specific synchronic category could be "Bodily feeling", and be in agregation relation with a category called "temperature", which could then be specialized in a "Hot" category, along a 3-levels hiearchy. 

Descriptems (ie. text excerpts from the interview) are used to justify the existence of the moments and the specific synchronic categories. You can use several descriptems for any moment or specific category. 

Before modeling the experience described in the transcription of a micro-phenomenological interview, you can highlight any part of the transcription with different colors, helping you decide which parts of the text may be later used as descriptems.

# Discovering the project editor
​
The μPMT project editor view is divided in different sections.

<img width="1282" height="670" alt="upmt00-project_editor" src="https://github.com/user-attachments/assets/76bb5b26-80aa-424c-8b4d-24e35c0addea" />

*  The **Interview panel** (left)  contains a list of all the interviews of the project. Clicking on an interview opens it on the center panel. New interviews can be added from here.

*  The **Generic synchronic model panel** (left) gives access to the generic synchronic model built from all the specific synchronic models in the project. It is called "Merged global generic model". It is composed of generic synchronic categories organized in a hierarchy, with three types of relations: generic abstraction, specialization, aggregation. For each category there are 2 number: the number of specific categories (instances) in the diachronic/synchronic specific model in the middle pane, and total number for all models diachronic/synchronic specific models. Clicking on these number gives access to the corresponding modeling elements in the middle pane. The generic synchronic categories can be reused (instanciated) by drag and dropping them in a specific synchronic model. The overview draws the hierarchy.

* The **diachronic/synchronic modeling space** (middle) is where the diachronic/synchronic model of an interview is created. A majority of the elements contained in this section can be moved/reordered by simple drag and dropping. This space is composed of two parts. 
    * The top part shows the general diachronic / synchronic model corresponding to the current interview. It is a sequential hierarchy of moments (diachronic specific categories). Each moment ha a name, it can be associated to descriptems justifying its existence, and have an associated specific synchronic model, which is represented as a miniature. 
    * The bottom part is the editor of the specific synchronic description of a moment. It allows to consult and modify the specific synchronic categories composing the specific synchronic model, their descriptems, and how they are organized in a hierarchy.
    
* The **Interview text area** (right) mainly contains the selected interview's text. Some annotating tools are available that allow to color the text's important parts. It is possible to drag and drop selected excerpts into the modeling space to create moments or categories, or further describe existing elements. Right click on a position in the texte gives access to the descriptems it is related to, and to the elements they are used to justify. 
​
# How to model the lived experience described in a transcription?

If you want that the modeling elements you create are associated to your name instead of "anonymous", click on the top-right user button, and type your name. Each modeling element you create will be associated with the chosen name, a creation date, and the date of the last modification. 
​
The following part assumes you've opened/created a project and are ready to start. 

The first step is to create a new interview.
​
* **to create a new interview**: give some metadata (name/id of the interviewee, possibly a date) and either
    * provide a file containing a transcription of an interview 
    * or directly paste the text of the interview. Warning: You can still modify the text here, but it will not be possible later.
​​
* **to highlight (annotate) a transcription excerpt**: use the annotation tools above the text. 
​
* **to remove or modify a highlight (annotation)**: right-click on it and use the bin icon.
​
One empty moment should be available in the modeling space.
​
* **to rename a moment**: click on the text in the upper part, and type the new name of the moment. 

* **to add a comment on a moment**: click on the comment icon, then type your comment. The comment icon will turn black if there is a comment.

* **to add a color to a moment**: click on the pen icon, and select a color. TODO_CHECK: how to deselect a color.

* **to add a descriptem to a moment**: select a excerpt of the text in the right pane, and drag and drop on the moment.

* **to access a descriptem and/or modify it**: click on the descriptem icon ('')to highlight the descriptem in the right pane, click on the text of the descriptem to see it in a dedicated window with some context (text before and after), from where you can also modify it by reselecting the adequate text and validating.

* **to create a new moment**, you have multiple possibilities. 
    * Click on the "+" button in one of the three areas around an existing moment: on the left (the new moment will be before), on the right (the new moment will be after), or under it (the new moment will be temporally contained into).
    * Use drag and drop. You can create a new moment by drag and dropping on one of the three areas either the "New Moment" element (this will create an empty moment), or an excerpt from the transcription (this will create an empty moment with this text as a descriptem). 

[**to merge two moment**: you can drag and drop one moment in an other. All descriptems of the dragged moment will be added into the second moment. Categories will also be added. CHECK]: # 

* **to reorder moments**, you can drag and drop any moment in any other available position. Drag it from its icon, ans drop it next to or under an existing moment. 
​
* **to delete a moment or category**: click on the element's menu (three-dot icon) and then click on "delete".
​
* **to describe synchronically a moment**: click on the bottom zone (with the tree icon) to open the specific synchronic model associated to this moment.   

* **to undo/redo any action**: with keyboard and menu [NOT AVAILABLE YET]
​
* **to save the project**: click on the top-middle "Clich here to save" button, or use shortcut (CTRL-X)

​
# How to create a specific synchronic model?

* Click on "new category" button, or drag and drop a generic synchronic category from left panel, or drag and drop a descriptem. This will create a new category respectively with the name SSCi (Specific Synchronic Category i), or with the name of the dropped generic category (instance), or with the SSCi name, but already associated to the descriptem.

* Rename categories by clicking on the name. Explore available names with text completion. When reusing an existing generic category, reuse useful subcategories by ticking them.

* Associate colors and comment to categories.

* Change the type of abtraction relation by clicking on the menu of the relation (three dots). Three abstractions are available 
    * generic abstraction (default)
    * aggregation abstraction (e.g. to express that a category has an attribute)
    * specialization abstraction (e.g. to express that a category has an associated value)

* Add a criterion to explain a relation by clicking on the text zone above it.

* Delete categories using the dotted menu. Note that you can also delete the whole sub-hierarchy

* Each SSC can be associated to descriptems. The number in the category correspond to the number of descriptems. Click on the number to show / hide the descriptems. 

* Add a new child category 
    * by drag and dropping a generic category on an existing category
    * by clicking on the "+" button on the sub-relation of an existing category
    * by using the menu on the sub-relation of an existing category

* Add a parent category by clicking on the area on the right / top of an existing category

* Drag a specific synchronic category and drop it on a moment to copy it and all its sub-categories

* Toggle horizontal / vertical disposition using the arrow buttons


# Misc

* All main modeling elements are associated to an icon on the left of their name
    * specific synchronic categories (SSC) have a white S
    * generic synchronic categories have a black S
    * specific diachronic categories (moments) have a white D
    * generic diachronic categories have a black D (not available now)

* Clicking on the icon of a modeling element toggles the highlight of this element

* All the comments are accessible in the right panel, by clicking on the "<< comment_icon" under the user icon. Clicking on the icon of the commented element highlights it in the model.

* Experimental views
    * Global diachronic view: the diachronic models for all the interviews
    * Descriptems: a table containing all the descriptems and associated information

* Currently designed / developed, **not to be used in production projects**
    * Detached models: synchronic generic models detached from the interviews that they were created from. Will be useful for collaborative work
    * Generic Diachronic Categories: create a hierarchy using a specific syntax in the comments of moments. /A/B in a moment named C means that it is an instance of two generic diachronic moments organized hierarchically called A and B