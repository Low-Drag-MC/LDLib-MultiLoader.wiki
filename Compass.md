## What is compass
Compass is a doucament system combine both ponder-like and quest book-like system.

You can create separate compass system for your mods and projects.

The compass is entirely file driven and requires no java code to be written.

The compass file should be placed in `/assets/project_id/compass/...`

## Structure
* `section`: The classification section in comapss, similar to the list on the left in quest. All configuration files are located at `/assets/project_id/compass/sections`.
* `node`: The node in the section is similar to a task node in questbook, and there are relationship between the nodes. All configuration files are located at `/assets/project_id/compass/nodes`.
* `pages`: The node json file points to a page, edited using `xml`. All configuration files are located at `/assets/project_id/compass/nodes`.

###