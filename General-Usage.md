# General Usage

## Main Form

![](https://i.imgur.com/NNs3HZe.png)

* Open DAT files using File->**Open**
* Save files use File->**Save** or **Save As**
* **Save As (No Optimize)** is for experimental purposes only and is **NOT** recommended unless you know what you are doing
* **View** can toggle visibility of the **Property** panel and the **Viewport**

* **Location**: shows the Location of the structure in the file as well as the path to it

## HSD Archive File Structure

The root nodes (also called symbols) inside the DAT file are the only structures that are named.

HSDRaw attempts the guess what kinds of structures are in the DAT, and parses and display accordingly.

***

* Nodes that appear in **Gray** are of currently unknown/unlabeled types 

![unknown nodes](https://i.imgur.com/fgAogql.png)

 _Note_: They are usually displayed as the relative offset from within their _parent_ Node

***

* Nodes that appear in **Black** are identified and usually given a unique icon or a yellow exclamation point

![](https://i.imgur.com/bk8VU0e.png)

***

* Nodes that appear in **Purple** can be double clicked to open in a special editor

![](https://i.imgur.com/6Z90WXi.png)

 _Note_: When editing a node in an editor, it cannot be expanded in the node tree

## Property Viewer

Clicking on a Node display its properties in the **Property View** panel. 

You can edit/view their properties here.

## Hex View

Hex view provides a look at the structure in hex. 

Note that pointers will be displayed as 00 00 00 00 in HSDraw.

You can poke values of memory here using the poke options to the left. Only recommended to advanced users.

## Viewport

The shared viewport can be used when opening certain Nodes that have editors. 

For example opening a coll_data will allow you render/interact with the collision data.

By default it will show nothing but a grid.