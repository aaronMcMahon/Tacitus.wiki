# Tacitus User's Guide

Tacitus consists of three views (Home, List and Network). The Home view allows you to create and open new projects, stage node information to be added, and view documents. The List view displays all nodes in lists organized by node type. It also allows you to interrogate the relationships between nodes (i.e. links). The Network view displays the project data as a node/link network map. Here you can add nodes (with the node information staged in the Home view), create links between nodes, delete nodes or links, and manipulate how the nodes are organized on the map.

## Home View
### Menu Items

Create a New Project - File->New

Open an Existing Project - File->Open

Start Network View - Graph->Network

Start List View - Graph->List

### Node Information Staging

Path Field - Folder location of project files. This is automatically populated when creating or opening a project from the menu items.

Type - Select the node type.

Nickname - The label for this node.

Description - More detailed description of this node.

File Location - Intended only for nodes of the "Document" type. Store file path or URL of a document. For websites, I usually cut and paste URLs from a browser. For files, use the "Browse..." button to navigate to its location.

Click the ">>" button to stage the information above into a queue.  Enter the info for more nodes if needed. Then proceed to the Network View to add them to your project.

### Browser

The bottom half of the Home View is an internet browser. Clicking on a Document node in either the Network or List views will feed the file location to this browser. Sometimes you need to close the Network or List view for this operation to occur.

## List View

Interrogate a node - click on any node to see its description and its parent child relationships.

Scroll - Press Page Up or Page Down button on keyboard.

## Network View

Left-click Node - Centers the view on the clicked node, provides that node's description, and highlights its parent-child relationships.

Right-click Node - Automatically organizes it parent and child nodes around the node clicked.

Right-click and Drag - Moves a node to new location on map.

Directional arrows - Pan view of the map.

Add Node Button - Adds a node from the queue created in Home View to the map. Click on the map to place a new node that has the information staged on the Home View. Hot key = 'N'

Add Edge Button - Click and drag from parent node to child node to establish a link. Hot key = 'E'

Open Doc Button - Click on Document node to return to the Home view and open the associated file.  Save your changes first!

Save Button - Saves changes to nodes and edges.  Hot key = 'F1'

Delete Node Button - Click on the offending node to delete. Hot key = 'Delete'

Delete Edge Button - Click and drag from parent node to child node to delete the edge between them. Hot key = 'Backspace'

Undo Button - Undo the last change made to nodes and edges.