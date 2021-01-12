Prerequisites:

* Have [Omix Vizualisation](http://www.omix-visualization.com/) installed and a valid Omix license.
* Have the [Omix plug-in](https://github.com/SysBioChalmers/OMIX_plugin)-in installed
* have a map to load into Omix either `.omx` (prefer this format) or `.net`

Most of the steps describe here refer to a functionalities of the [Omix plug-in](https://github.com/SysBioChalmers/OMIX_plugin), thus you are strongly advise to read the [Omix plugin wiki](https://github.com/SysBioChalmers/OMIX_plugin/wiki) when going through them.

### List of initial steps to perform on newly generated maps (on `.net` file)

I1. save as .omx file.

I2. Import the style.omx file.

I3. Because label positions are not updated ("center" by default) when the `.net` is loaded for the first time, you must load the `.net` file in the data manager and run `Extras` > `Apply net file label placement` to restore the placements.

I4. Run `Extras` > `Fix pathway/comp font`.

I5. Run `Extras` > `Fix metabolites and enzymes`.

I6. Re-save the file.

### Beautify the maps

#### Pre-requisite

Make sure the map is properly connected. Adding new connections, might force to change a big part of map layout to group the nodes newly connected. Run `find connecting nodes` (under 'Extras' menu); this function displays the list of metabolites that CAN be or SHOULD be merged into on single node on the map. Users must estimate whether it is possible to move the nodes close together (with all their attached nodes) and merged them. Doing so you will notice that a lot of nodes must be re-positioned (e.g., by filling the gaps) because entire pathways have been move to other place.

Metabolites listed by `find connecting nodes` are both currency and no-currency, one should prioritize merging no-currency metabolites especially the one only found in two copy on the map. Currency can be merged if for instance the metabolite exist in 2 or 3 copies on the map.

### Main rules

**At this point, the work is only about changing coordinates by moving nodes. Do not change the connectivity unless you notice a need to connect or duplicate a node to simplify the topology of the map.**

To prettify a map the user must adjust properly the positions of each elements/(sub)networks by following these rules:

M1. Create a clear representation of the network by doing a orthogonal layout of the subsystem paths; main metabolites and reactions must be connected with direct or with 90 degree-angle bend polyedges only. Main edges* of reactions must be aligned in possible. Do not place reactions in a 90 degree turn/angle, only be metabolites should be positioned in such 'corner'.

Before

![no_orthogonal_layout](https://github.com/SysBioChalmers/OMIX_plugin/blob/master/doc/images/no_orthogonal_layout.png)

After

![orthogonal_layout](https://github.com/SysBioChalmers/OMIX_plugin/blob/master/doc/images/orthogonal_layout.png)

M2. Edges must not be too long or too short if possible. Ideally direct edge should all the same size: ~200-250 pixels long. Reorganize the network layout to reduce edges length.

![long_edge](https://github.com/SysBioChalmers/OMIX_plugin/blob/master/doc/images/long_edge.png)

M3. For a given reaction, reactants and products should be positioned on either side of the reaction and not mixed.  The `PRN` function is trying to determine where to position the currency metabolites according to the position of the main metabolites. (read more in the `PRN` section of the Omix doc).

![reactant_product_grouped](https://github.com/SysBioChalmers/OMIX_plugin/blob/master/doc/images/reactant_product_grouped.png)

M4. For a given reaction, currency metabolites should be positioned according to the following priority: 1) outside a cycle 2) on the top of the reaction (horizontally oriented) / on the right side (vertically oriented).

M5. For a given reaction, connected enzymes should be grouped together (using the [grid function](https://github.com/SysBioChalmers/OMIX_plugin/edit/develop/README.md#grid-keyboard-shortcut-shift-g)) and positioned according to the following priority: 1) opposite to the currency metabolites 2) inside a cycle 3) bottom (horizontally oriented reaction) / left (vertically oriented reaction). (see rule `M5`)

M6. Some reaction are connected to several currency metabolites, if there are to many nodes or labels are too long you may align vertically some of the currency metabolites with the first currency metabolites (i.e. closest to the reaction node).

[image here]

M7. All subsystem's/metabolite's/enzyme's/reaction's labels should be visible and readable, but do not change the position of the labels anymore and do not change the font!

M8. Edges should not cross anything and should not overlap. Exceptions on edge-edge crossing are allowed when the topology requires it. Edges of enzymes connected to the same reaction can overlap to each other, it is not reported by the `find overlaps` function, they are not all exported into the SVG.

M9. Subsystem's labels must be positioned close to their network/reactions. Introduce line breaks in labels if you need to fit the label in a smaller regions. To do so use either the `Update synonym` function or the `Fix pathway/comp font` function. **Do not use Shift+Enter** to add line breaks.

M10. Try to keep some space between edges/nodes from different sub-networks/subsystems.

M11. Try to keep the maps as compact as possible without making it too crowded and keep the global shape of the map as a rectangle, adapted for widescreen.

### Additional rules

M12. Metabolites/reactions in a same subsystem/network should be aligned horizontally or vertically if possible. Prioritize main metabolites over currency ones.

![same_row_aligned](https://github.com/SysBioChalmers/OMIX_plugin/blob/master/doc/images/same_row_aligned.png)

M13. For a given reaction, currency reactants/currency products should be aligned at the same distance of the main edges* of the reaction (done automatically if you run `PRN` after selecting the reaction).

M14. Currency metabolites and enzymes should not overlap with any subsystem's path (visible around reactions/no-currency metabolites/main edges*). So space them enough.

![subpath_overlap](https://github.com/SysBioChalmers/OMIX_plugin/blob/master/doc/images/subpath_overlap.png)


**Finally, Do not create overlap errors. Run the function [find overlaps](https://github.com/SysBioChalmers/OMIX_plugin/tree/develop/README.md#find-overlaps) when you estimate the map finished.**

*main edges are the ones the subsystem color in the background. Main/no-currency metabolites are connected by main edges and have a ellipse shape, while currency metabolites have a black-dot shape.

List of steps to perform on the subsystems:

- to apply of the .net files (newly generated maps):
  - save the file as `.omx`

- to apply during the editing of the `.omx` file:


### Specific rules for compartment maps

C1. Nodes belonging to the same subsystem should be grouped together even if disconnected. The goal is to be able to generated subsystem maps from the compartment maps, and to reduce the among of work on beautify the subsystem maps.

![subsystem_nodes_together](https://github.com/SysBioChalmers/OMIX_plugin/blob/master/doc/images/subsystem_nodes_together.png)

C2. The compartment must include one OMIX compartment, run `Extras` > `Fix compartment` to automatically position the compartment around all the nodes and subsystem labels in the maps. The Mitochondria map is the only exception, it contains already a compartment name _inner membrane_ manually positioned, **do not** run `Extras` > `Fix compartment` on this map.

### Specific rules for subsystem maps

List of rules to consider **in addition** to the main ones If rules seem contradictory the ones in this section prevail.

S1. The list of main rules used to make compartment maps must be apply to make the subsystem maps.

S2. Compartments must have their own compartment box, nodes must try to fill all the space in the box to avoid empty regions. If the network contains nodes in the Cytosol, the Cytosol must **not** have a compartment box visible (set width and height to 0), only the label must be visible.

S3. The label of the compartment must be located inside the compartment box, on the top, preferentially left corner. The size of the compartment label must be proportional to the size of the map, the minimum size is 72px, the maximum size is 200px. Just make sure it doesn't look weird and do not occupy to much space.

S4. In case of a single compartment map, the bounds of the compartment's box must be rectangular, adapted for wide screen. In case of multiple compartment boxes, The shape of the final map must be rectangular. In both cases the map must stay compact.

S5. Compartment boxes at the same cellular level should be preferentially vertically aligned and/or horizontally aligned when it does not go again rule `S4`. Distance between boxes is to be debated, let says 200px if there are no transports reactions between the 2 compartments.

S6. Transport reactions connect metabolites between compartments, metabolites should be placed closer as possible to the border of the compartment to reduce the length to the transport reactions.

S7. Transport reactions must be orthogonal, preferentially vertically or horizontally aligned. The reaction's node must be placed in biggest (biology speaking) size is both compartments have a box. Otherwise, for transport involving the Cytosol, the node should be placed on the separator line.

S8. Subsystem maps may contain join reactions, Those reaction are not colored, because are not in the current subsystem nor in transport reactions subsystem. They join disconnect part of the subsystem network. Those reactions must be integrated in the layout network as if they were part of the current subsystem but must still remain uncolored.

S9. The label of the subsystem must be placed on top of the map and centered, it should not be inside any compartment box.

S10. The Extracellular compartment should be localized on the left side of the Cytosol, the box should be created as other compartments (!= Cytosol). Only the right most vertical edge of the box is exported as a separator line in the SVG. The separator line should separate the two compartments on their full height. A second Extracellular compartment can be created on the right side of the Cytosol and should be name "Extracellular2" with "Extracellular" as synonym. This special naming trigger the SVG exporter to use left most vertical edge as separator.


