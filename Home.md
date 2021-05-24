Welcome to the Snippet wiki! This area will act as a manual for how to use Snippet. Snippet is very early in development. As the program evolves, the wiki will be updated to include changes and additions on how to use the application.

[[Images/Overview.png]]

# Table of Contents
* [Overview](#Overview)
* [Workspace](#Workspace)
	* [Snippets](#Snippets)
		* [Create Snippets](#Create-Snippets)
		* [Edit Snippets](#Edit-Snippets)
		* [Connecting Snippets](#Connecting-Snippets)

## Overview
Snippet is a visual programming language that attempts to utilize the efficiency of text programming combined with a graph of nodes representing the flow of data. Each node represents a "snippet", or a small bit of executable Lua code. These snippets can be connected together to form a chain which can execute each snippet in order. Developers can manage these snippets through a workspace.

## Workspace
The Workspace is the area in which developers can create, edit, delete, and connect snippets together to form a program. All workspaces come with default, non-deletable snippet called 'main'. This is the default entry point for all workspaces.

### Snippets
Snippets are small pieces of executable code that are stored in each node. They are programmed in the [Lua](https://lua.org) programming language and have access to the standard libraries at the moment. This may change in the future based on features implemented for Snippet such as online networking.

#### Create Snippets
New snippets can be created using the context menu in an empty area of the workspace.

[[Images/Overview_Snippets_Create.png]]

Once a new snippet is created, an editor window is presented with the name of the snippet highlighted for edit.

[[Images/Overview_Snippets_Create_Rename.png]]

#### Edit Snippets
Snippets can be edited by either double-clicking on a snippet, or throught the context menu.

[[Images/Overview_Snippets_Edit.png]]

#### Connecting Snippets
Snippets can be connected together to chain the execution of snippets from the 'main' snippet. When snippets are chained, they are executed in order. Return values from one snippet can be passed to the next snippet, which can be accessed through variables called 'argN' where N is the index of the return value. An example would be a snippet returning a single value and the next snippet referencing this value through 'arg0'.

[[Images/Overview_Snippets_Connected.png]]
