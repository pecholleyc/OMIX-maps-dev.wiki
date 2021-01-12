# Re-sync metabolic maps

Models are evolving therefore existing metabolic maps need to be updated. To get an overview
of the changes to performed on the maps use the [MapChecker Java script](https://github.com/SysBioChalmers/HMA_Sandbox/blob/master/Pierre/JavaMapTools/MapChecker.java). The modifications listed by the function are more accurate than the one that will be listed using the `validation file` because 1) the script can load a file of *join reactions* and ignore them in the final listing, 2) the script includes a function that try to ignore the differences in metabolite names due to multi-line characters. Both features allow to remove unnecessary reported errors that may appear in Omix when using a `validation file`.

The following guide assume the map to update is already well constructed and clean and running the `validate` function (with the old version of the `validation file`) should not return errors such as the one reporting missing metabolites/reactants/products/enzymes/reactions errors.
If not maybe start [here](https://github.com/pecholleyc/OMIX-maps-dev/wiki/Maps-construction).

# Steps to re-sync a map

1 - Load the map to update (the `.omx` file)

While the .net and `.omx` file should contain the same information regarding the network (nodes and their connectivity) the `.net` file is loaded with some flaws (color of some labels, police font, no file in the [Data Manager](https://github.com/SysBioChalmers/OMIX_plugin/wiki/Data-manager)). So prefer the use of the `.omx` if not available use the `.net`.

2 - Load the corresponding [validation file](#validation-files) of the chosen the map using the [Data Manager](https://github.com/SysBioChalmers/OMIX_plugin/wiki/Data-manager)

If you open a map to re-sync for the first time make sure the correct `validation file` is loaded (must corresponds to the version of the model you are syncing the map on). Indeed, a `validation file` may be pre-loaded in the [Data Manager](https://github.com/SysBioChalmers/OMIX_plugin/wiki/Data-manager) when opening an `.omx` file but it might be linked to an incorrect/old version.

3 - Run [validate](https://github.com/SysBioChalmers/OMIX_plugin/wiki/Validation-tools#validate) - 'Validate' button located in top bar

The log [message box](https://github.com/SysBioChalmers/OMIX_plugin/wiki/Installation#log-messages-box) shows a list of problems reported by the function. **Read the [documentation](https://github.com/SysBioChalmers/OMIX_plugin/wiki/Validation-tools#validate) of the `validate` function to get some insight about the problems listed**.

4 - Focus first on the errors formatted as:
> "Reactant/product {ID} for reaction {rID} is missing" that are "AUTO FIXED"  
>	(the "AUTO FIXED" word should be written just under the error reported)

The function has fixed this type of error by inverting edges, meaning that some flaws may have been created on the map layout: reactants/products might be located on the wrong 'side' of the reaction, with possibly reactants and products mixed. (see rule # [link]). Such flaws are difficult to detect and will not be reported anymore the next run of Validate function. To fix them look at each reaction and manually relocated the metabolites or run the [PRN function](https://github.com/SysBioChalmers/OMIX_plugin/wiki/Drawing-tools#prettify-reaction-neighbors-prn-keyboard-shortcut-shiftd) if needed.

5 - Then clear the log message box and hit the `validate` button again and fix the listed issues:

 * 5.1 - remove reactions to be deleted

 **Beware that not all the reactions reported should be deleted.** Indeed *Joined reactions* on **subsystem maps** are reactions added to enhance the map connectivity, these reactions are not assigned to the current subsystem (not highlighted) so are easy to differentiate from the ones that must be really removed. (see also error #13 in the [validate function](https://github.com/SysBioChalmers/OMIX_plugin/wiki/Validation-tools#validate) documentation.

 * 5.2 - add missing product/reactant

Look if a metabolite closes to the reaction can be simply connected. Otherwise create (or duplicate an existing one) the missing metabolite and connect it to the reaction.

 * 5.3 - remove additional metabolites

You might revisit the reactions of step 5.2, take time to fix the layout of the reaction this time.

 * 5.4 - remove additional enzymes

 The function may report errors such as 'Enzyme {eid} is not in the component list' (the left sidebar) but if it is not true,
 and that {eid} nodes are on the map, then save the map and reload it. Errors should not appear the next time you run the `validate` function.

 * 5.5 - add missing reactions / metabolites / enzymes

The new metabolites are probably linked to the new reactions. Try to find existing and unique metabolite nodes and add the reaction at that position. Also use the [find connecting node](https://github.com/SysBioChalmers/OMIX_plugin/wiki/Validation-tools#find-connecting-nodes) function to help you to find duplicated nodes, and merge them.

6 - Focus on the other listed issues but ignore or double checked before fixing type of errors in the following list:

	* Metabolite/enzyme name X (ID) should be Y

Run the` validate` function until there is no more relevant errors.

7 - Run [find connecting node](https://github.com/SysBioChalmers/OMIX_plugin/wiki/Validation-tools#find-connecting-nodes) and re-compact the map if needed

8 - Finally run and fix the errors reported by the [validate enzyme](https://github.com/SysBioChalmers/OMIX_plugin/wiki/Validation-tools#validate-enzyme-positions) and the [Find overlaps](https://github.com/SysBioChalmers/OMIX_plugin/wiki/Validation-tools#find-overlaps) functions.


