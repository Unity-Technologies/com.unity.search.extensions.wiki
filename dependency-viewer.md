# Dependency Viewer

The Dependency viewer is a new prototype tool that is built on the Search ecosystem. The Dependency viewer allows a user to alway know the dependencies (both Uses and Using) of any objects (GameObjects or assets) that is currently selected. Also, the Dependency viewer has a lot of useful report that informs the user about their project: broken dependencies, missing assets, most used assets. 

## Opening Dependency Viewer

The Dependen Viewer can be found in the menu `Window->Search->Dependency Viewer`:
![](images/search_menu_dependency_viewer.png)

This menu will open the tool in a mode where the global selection is tracked and each time it changed, dependencies of the selected object(s) are displayed.
![](images/dependency_viewer.png)

As soon as you open the window, an asynchronous build of the Dependency database will start. This is a quick process that won't block you from using the editor. When dependency indexing is done you will see a log in the Console window:
![](images/build_dependency_log.png)

From now on the the Dependency viewer is ready to be used.

## Dependency Viewer Tour

### Tracking the current selection
By default, the dependency viewers which dependencies are Used by the selection and which objects are using any objects in the selection. Each time an item is added or removed to the selection the Dependency Viewer will update. Notice that we show only direct dependencies: that is dependencies at a **single** level of indirection from the selection.

Note that we show dependencies that are assets or GameObjects *in the currently opened scene*.

// TODO: add gif of selection tracking

### Double clicking

Double clicking on an item in the Dependency Viewer will "explore" all dependencies of this item. This workflow can be used to dig deeper into the dependency graph of a specific object.

// TODO: add gif ofdouble clicking

### Dependency Toolbar
Everything that can be interacted with in the Dependency Viewer is located in the main toolbar. This is where you will find the:

- History navigation buttons
- Scene Filter (to show or hide dependency GameObjects in the current scene)
- Build button: to refresh the Dependency Database if assets have changed on disk.
- Columns Filter Allow a user to show of hide any columns in order to get a more compact view.
- Report/Mode selection: this button allows you to customize what type of dependencies are showed: *Uses*, *Used By* or both. It allows also to select any Dependency Reports or Dependency Queries that are part of your project.
- Lock button: this will lock the Dependency viewer on the current set of objects and will stop tracking selection.

![](images/dep_toolbar.png)

### Dependency History
We store an history of dependencies that have been explored. Using the 2 History navigation buttons you can come back to previous dependency sets.

### Right click on an item

Right clicking on any items shows a menu with useful dependency related actions:

- Select: this will select the object in the editor.
- Add to favorite: this item will be part of the Favorites and will always be sorted at the top of any list it is part of (Uses or Used By).
- Copy GUID: put the guid of this object in the OS Clipboard
- Copy Relative Path: put the *project* path of this object in the OS Clipboard
- Copy Absolute Path: put the absolute path of this object in the OS Clipboard
- 

![](images/dep_item_right_click_menu.png)

## Tweaking the UI

You can slightly tweak the appearance of the Dependency Viewer by right-cliking on a list (Uses or Used By) column header:

![](images/dep_column_right_click_menu.png)

This menus allows you to show or hide any of this list column.

Or it can be used to edit the display of a column:

// TODO gif/mage of the edit dialog

### Open in Search
The Open in Search menu item is used to open the (Quick)Search window with the dependency query that was used to populate a specific list.


This can be especially useful to explorer how some of the Dependency Reports are built:


## Dependency Reports

![](images/dep_reports_menu.png)

## Project Browser Integration

### Asset usages
![](images/project_browser_integration.png)

### Asset Dependency Right click Menu
![](images/project_browser_dependency_menu.png)

## Dependency Database

### How dependencies are found
The Dependency [Search Provider](https://docs.unity3d.com/2021.2/Documentation/ScriptReference/Search.SearchProvider.html) crawls all the files in your project and search for anything resembling an asset references:

- Any GUID in a text file (yaml, json, etc)
- Any hardcoded file name in a C# file

When a GUID is found we try to resolve it against the asset of your project. If an asset is found, we add a dependency linked between the file containing the GUID and the referenced asset.

### Ignoring dependencies

![](images/project_browser_dependency_menu.png)

## Extending the Dependency Workflow

### Creating new Dependency Reports

###  Dependency Search Query