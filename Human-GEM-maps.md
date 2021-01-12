Human-GEM maps (available [here](https://github.com/SysBioChalmers/Human-maps)) have been created with [Omix Vizualisation](http://www.omix-visualization.com/) and a OMIX [plug-in](https://github.com/SysBioChalmers/OMIX_plugin) developed at [Sysbio](https://github.com/SysBioChalmers).

### Back story

Maps were original aimed for HMR 2.0 metabolic Model (HMR 2.0) and were imported into OMIX from SBML files (location unknown). Maps imported this way do not contain any layout, therefore nodes have been manually positioned to construct and draw the metabolic network until 2017-09. At that time 13 compartment maps (including extracellular and boundary maps) were planned, but only 3-4 maps were mostly done. Others had the nodes and the connectivity but not the layout.

During the following months the work on the maps was on pause, and some decisions were slightly reconsidered: It was decided to draw only 11 compartment maps and to not draw all reactions of the metabolic model. The list of compromises are detailed in the sections below.

Since 2018-03 a plug-in for OMIX has been continuously developed and improved to speed up the construction of the maps and to make sure the maps and the model are synchronized (using `validation files`). The plug-in has been then extended to export the maps into SVG format and later `.net` format, a CSV custom format easy to read/modify/write and to be re-imported into OMIX. At that time HMR 2.0 was outdated and have been replaced by Human-GEM, that included most of the HMR 2.0 reactions.

With the help of [utility scripts](https://github.com/SysBioChalmers/HMA_Sandbox/tree/master/Pierre/JavaMapTools) developed in parallel with the OMIX plug-in (they were initial integrated in the plug-in code), HMR 2.0 compartments maps have been modified programmatically and re-imported into `.net` file to include the human1 changes. Then many people have worked to finalize the compartments maps. Those maps were also exported into SVG, and are today displayed on the [Metabolic Atlas](www.metabolicatlas.org) online platform.

Around summer-autumn 2018 a partnership between Metabolic Atlas and [The Human Protein Atlas](https://www.proteinatlas.org/) was achieved, and it was planned to draw subsystem maps in addition to compartment maps for the HPA website. Using the utility scripts, the subsystems maps (`.net`) have been generated from the `.net` of the compartments maps and were re-imported, beautified and save into `.omx` files.

Here are the list of changes decided for the first release on Metabolic Atlas:

`Computed with Human version 1.0.0 unless specified otherwise`

## Compartment maps
**No maps for the following compartments:**
* Extracellular
* Boundary
* Inner Mitochondria Membrane (but reactions are included in the Mitochondria map)

|| Reaction only in the compartment (=excluded from maps) | Total reactions (at least one of the metabolites in the compartment)|
|-|-|-|
|Extracellular| 258 |5132|
|Boundary|0|1920|
<!-- 
SQL queries:
# with at least one meta in the compartment
- select count(*), name from reaction_compartment, compartment where 
compartment.id = compartment_id and name in ('Boundary', 'Extracellular')
group by name
# compartment specific
- select count(*), compartment from reaction where 
compartment = 'Boundary' or compartment = 'Extracellular'
group by compartment
-->

**Reactions excluded from the compartment maps:**
* transport reactions* without enzyme
  * exception with the Inner Mitochondria Membrane reactions
* reactions in ‘Artificial reactions’, ‘Exchange/demand reactions’,
 ‘pool reactions’ and 'R group synthesis' subsystems

`* 'Transport reactions' **do not** refers to the reactions assigned to the 'Transport reactions' subsystem (but most of them are), but to any reaction that involves a metabolite compound in multiple compartment. e.g. ATP[c] and ATP[g] in the equation.`  See [appendix](#transport-reactions) for more detail.

|| Total reactions | reactions excluded from the maps
|-|-|-|
| Artificial reactions| 16| 16|
| Bile acid biosynthesis| 243| 1|
| Carnitine shuttle (mitochondrial)| 112| 2|
| Carnitine shuttle (peroxisomal)| 8| 1|
| Drug metabolism| 573| 317|
| Exchange/demand reactions| 1911| 1911|
| Fatty acid oxidation| 549| 60|
| Glycerophospholipid metabolism| 218| 2|
| Miscellaneous| 120| 18|
| N-glycan metabolism| 151| 9|
| Pool reactions| 47| 47|
| Protein assembly| 26| 1|
| R group synthesis| 50| 50|
| Sphingolipid metabolism| 141| 1|
| Transport reactions| 4247| 1862|
| Xenobiotics metabolism| 27| 2|

<!--
with Q1 (st, n, lr) as (
	select subsystem_str as st, count(*) as n, string_agg(reaction.id, ', ') as lr from reaction where
	subsystem_str in ('Exchange/demand reactions', 'R group synthesis', 'Pool reactions', 'Artificial reactions') or
	is_transport = true and id not in (select reaction_id from reaction_modifier) group by subsystem_str
), Q2 (st, n) as (
	select subsystem_str as st, count(*) as n, string_agg(reaction.id, ', ') as lr from reaction, Q1 where
	reaction.subsystem_str = Q1.st group by subsystem_str
) 
select Q1.st, Q2.n, Q1.n, Q1.lr from Q1, Q2 where Q1.st = Q2.st order by Q1.st
-->

### Cytosol

The Cytosol has been split into multiple maps, each containing a predefined list of subsystems. The HMR 2.0 had 6 cytosol maps. The new lists of subsystems have been [computed](#split-cytosol) by grouping the subsystems that share the most of metabolites (excluding common metabolites such as H20, H+, etc..) in order to minimize the loss of node's connections. As results 5 groups/sub-networks (maps) were retained.

Groups of subsystem per cytosol map:

| Cytosol1 (425)                                             | Cytosol2 (1023)                               | Cytosol3 (642)                                                | Cytosol4 (775)                                   | Cytosol5 (585)                                   |
| ---------------------------------------------------------- | --------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------ | ------------------------------------------------ |
| Androgen metabolism (21)                                   | Acyl-CoA hydrolysis (61)                      | Beta oxidation of phytanic acid (peroxisomal) (1)             | Aminoacyl-tRNA biosynthesis (21)                 | Alanine, aspartate and glutamate metabolism (19) |
| Bile acid biosynthesis (117)                               | Acylglycerides metabolism (17)                | Fructose and mannose metabolism (23)                          | Amino sugar and nucleotide sugar metabolism (31) | Arginine and proline metabolism (51) |
| Bile acid recycling (1)                                    | Arachidonic acid metabolism (77)              | Fructose and Mannose metabolism (23)                          | Nicotinate and nicotinamide metabolism (27)      | beta-Alanine metabolism (12) |
| Cholesterol metabolism (15)                                | Carnitine shuttle (cytosolic) (57)            | Galactose metabolism (14)                                     | Nucleotide metabolism (48)                       | Biopterin metabolism (17) |
| Cholesterol biosynthesis 3 (Kandustch-Russell pathway) (16)| Carnitine shuttle (endoplasmic reticular) (9) | Glycolysis / Gluconeogenesis (32)                             | CoA synthesis (2)                                | Biotin metabolism (7) |
| Cholesterol biosynthesis 2 (4)                             | Eicosanoid metabolism (25)                    | Glycosphingolipid biosynthesis-ganglio series (37)            | Protein assembly (25)                            | Butanoate metabolism (5) |
| Cholesterol biosynthesis 1 (Bloch pathway) (27)            | Ether lipid metabolism (12)                   | Glycosphingolipid biosynthesis-globo series (10)              | Protein degradation (18)                         | Cysteine and methionine metabolism (40) |
| Estrogen metabolism (34)                                   | Fatty acid activation (cytosolic) (67)        | Glycosphingolipid biosynthesis-lacto and neolacto series (51) | Protein modification (10)                        | Folate metabolism (29) |
| Glucocorticoid biosynthesis (7)                            | Fatty acid biosynthesis (even-chain) (29)     | Glycosphingolipid metabolism (5)                              | Purine metabolism (89)                           | Glutathione metabolism (10) |
| Glycosylphosphatidylinositol (GPI)-anchor biosynthesis (4) | Fatty acid biosynthesis (odd-chain) (29)      | Inositol phosphate metabolism (58)                            | Pyrimidine metabolism (50)                       | Glycine, serine and threonine metabolism (33) |
| N-glycan metabolism (48)                                   | Fatty acid biosynthesis (unsaturated) (32)    | Pentose and glucuronate interconversions (15)                 | ROS detoxification (3)                           | Histidine metabolism (18) |
| O-glycan metabolism (1)                                    | Fatty acid desaturation (even-chain) (12)     | Pentose phosphate pathway (26)                                | Pantothenate and CoA biosynthesis (13)           | Lysine metabolism (19) |
| Steroid metabolism (38)                                    | Fatty acid desaturation (odd-chain) (2)       | Pyruvate metabolism (23)                                      | Isolated (134)                                   | Metabolism of Other Amino Acids (15) |
| Terpenoid backbone biosynthesis (8)                        | Fatty acid elongation (even-chain) (20)       | Sphingolipid metabolism (38)                                  | Miscellaneous (29)                               | Phenylalanine, tyrosine and tryptophan biosynthesis (148) |
|Vitamin D metabolism (16)                                   | Fatty acid elongation (odd-chain) (12)        | Starch and sucrose metabolism (24)                            | Ascorbate and aldarate metabolism (13)           | Porphyrin metabolism (16) |
| Drug metabolism (51)                                       | Fatty acid biosynthesis (48)                  | Tricarboxylic acid cycle and glyoxylate/dicarboxylate metabolism (17) | Linoleate metabolism (27)                | Propanoate metabolism (9) |
| R group synthesis (17)                                     | Glycerolipid metabolism (71)                  | Phosphatidylinositol phosphate metabolism (2)                 | Metabolism of xenobiotics by cytochrome P450 (129) | Riboflavin metabolism (6) |
|                                                            | Glycerophospholipid metabolism (151)          | Peptide metabolism (242)                                      | Retinol metabolism (58)                          | Serotonin and melatonin biosynthesis (20) |
|                                                            | Leukotriene metabolism (44)                   | Oxidative phosphorylation (1)                                 | Vitamin E metabolism (23)                        | Sulfur metabolism (9) |
|                                                            | Lipoic acid metabolism (8)                    |                                                               | Vitamin A metabolism (16)                     | Thiamine metabolism (6) |
|                                                            | Omega-3 fatty acid metabolism (53)            |                                                               | Vitamin C metabolism (1)                      | Tryptophan metabolism (11) |
|                                                            | Omega-6 fatty acid metabolism (28)            |                                                               | Xenobiotics metabolism (7)                    | Tyrosine metabolism (54) |
|                                                            | prostaglandin biosynthesis (61)               |                                                               | Vitamin B2 metabolism (1)                     | Valine, leucine, and isoleucine metabolism (12) |
|                                                            | Triacylglycerol synthesis (8)                 |                                                               |                                                  | Vitamin B12 metabolism (2) |
|                                                            | Fatty acid oxidation (87)                     |                                                               |                                                  | Vitamin B6 metabolism (11) |
|                                                            | Triglycerides formation (3)                   |                                                               |                                                  | Phenylalanine metabolism (1) |
|                                                            |                                               |                                                               |                                                  | Heme degradation (2) |
|                                                            |                                               |                                                               |                                                  | Heme synthesis (2) |
|                                                            |                                               |                                                               |                                                  | Urea cycle (1) |

(Performed on Human1 0.5.x)

**No duplication of reactions in cytosol**
* Multi-compartment reactions have been drawn in all the compartments but the Cytosol, e.g. a transport reaction between Mitochondria and Cytosol will be located in the Mitochondria compartment map only (and not found in the Cytosol maps to avoid duplication). Consequently all reactions that involve metabolites in Cytosol + extracellular exclusively or Cytosol + Boundary exclusively, are not on any compartment maps.

Cytocol + Boundary:

| Subsystem | Reaction excluded from the maps | Reaction with enzyme |
| -| - |-|
| Artificial reactions | 1 | 0 |
| Exchange/demand reactions | 182 | 0 |
| Fatty acid oxidation | 7 | 0 |
| Protein assembly | 1 | 0 |

Cytosol + Extracellular:

| Subsystem | Reaction excluded from the maps | Reaction with enzyme |
| -| - |-|
| Bile acid biosynthesis | 2 | 2 |
| Bile acid recycling | 31 | 31 |
| Drug metabolism | 246 | 69 |
| Exchange/demand reactions | 1 | 0 |
| Fatty acid oxidation | 38 | 2 |
| Glutathione metabolism | 2 | 0 |
| Glycerophospholipid metabolism | 2 | 0 |
| Miscellaneous | 1 | 0 |
| Sphingolipid metabolism | 1 | 0 |
| Transport reactions | 2804 | 1978 |

<!--
with EXTRA_only (id, c) as (
	select reaction_id, count(*) as c from reaction_compartment where
	reaction_id in (
		select reaction_id from reaction_compartment where
			compartment_id = (
				select id from compartment where name = 'Extracellular'
			))
	group by reaction_id having count(*) = 1
),
BOUNDARY_only (id, c) as (
	select reaction_id, count(*) as c from reaction_compartment where
	reaction_id in (
		select reaction_id from reaction_compartment where
			compartment_id = (
				select id from compartment where name = 'Boundary'
			))
	group by reaction_id having count(*) = 1
),
CYTOSOL_only (id, c) as (
	select reaction_id, count(*) as c from reaction_compartment where
	reaction_id in (
		select reaction_id from reaction_compartment where
			compartment_id = (
				select id from compartment where name = 'Cytosol'
			))
	group by reaction_id having count(*) = 1
),
CB_only (id) as (
select reaction_id from reaction_compartment where
	reaction_id in (
		select reaction_id from reaction_compartment where
		compartment_id = (
			select id from compartment where name = 'Cytosol'
		)
	) and reaction_id in (
		select reaction_id from reaction_compartment where
		compartment_id = (
			select id from compartment where name = 'Boundary'
		)
	) group by reaction_id having count(compartment_id) = 2
),
CE_only (id) as (
select reaction_id from reaction_compartment where
	reaction_id in (
		select reaction_id from reaction_compartment where
		compartment_id = (
			select id from compartment where name = 'Cytosol'
		)
	) and reaction_id in (
		select reaction_id from reaction_compartment where
		compartment_id = (
			select id from compartment where name = 'Extracellular'
		)
	) group by reaction_id having count(compartment_id) = 2
),
CE (id) as (
select reaction_id from reaction_compartment where
	reaction_id in (
		select reaction_id from reaction_compartment where
		compartment_id = (
			select id from compartment where name = 'Cytosol'
		)
	) and reaction_id in (
		select reaction_id from reaction_compartment where
		compartment_id = (
			select id from compartment where name = 'Extracellular'
		)
	) group by reaction_id having count(compartment_id) > 2
),
BC (id) as (
select reaction_id from reaction_compartment where
	reaction_id in (
		select reaction_id from reaction_compartment where
		compartment_id = (
			select id from compartment where name = 'Cytosol'
		)
	) and reaction_id in (
		select reaction_id from reaction_compartment where
		compartment_id = (
			select id from compartment where name = 'Boundary'
		)
	) group by reaction_id having count(compartment_id) > 2
)
select subsystem_str, count(*) from reaction where id in (
	select id from CE
	-- select id from CE_only
) 
group by subsystem_str order by subsystem_str
-->

Reactions that involve more than this 2 compartments are found only in the 'Artificial reactions' subsystem.

## Subsystem maps
No maps for the following subsystem:

|Subsystem | comment |
|-|-|
| Alkaloids Biosynthesis | |
| Isolated | |
| Transport reactions| |
| CoA synthesis| |
| Hippurate metabolism | |
| Miscellaneous | |
| Artificial reactions | |
| Exchange/demand reactions | |
| Pool reactions |  | 
| Carnitine shuttle (endoplasmic reticular) | |
| Carnitine shuttle (mitochondrial) | |
| Carnitine shuttle (cytosolic) | |
| Carnitine shuttle (peroxisomal) | |
| Beta oxidation of odd-chain fatty acids (peroxisomal) | |
| Vitamin B2 metabolism | |
| Glutamate metabolism | |
| R group synthesis

It was initially planned to have the transport reactions visible on the subsystems maps. But even by reducing the transport reactions to the strict minimum, the layouts on the maps were difficult to draw so it was decided to drop them out for now.

## UPDATES

to come

## Appendix

#### Transport reactions:

Definition 1: Any reaction in the subsystem 'Transport reactions'
Definition 2: Any reaction that involves a metabolite compound in multiple compartment between reactants and products
Example:

| ID | Equation |
|-|-|
| 10FTHFtm |	**m00266**c => **m00266**m |
| 12HARACHDte |	**m00324**c + m01371c + m02040c => **m00324**s + m01285c + m02039c + m02751c |


The model contains 4247 reactions annotated in the subsystem 'Transport reactions'. If we consider the second definition, among the 4247 reactions, 48 are not transport reactions.

Transport reactions according definition 2:

| Subsystem | # transport reactions | # transport reactions without enzyme |
|-|-|-|
| Artificial reactions | 1 | 1 |
| Bile acid biosynthesis | 4 | 1 |
| Carnitine shuttle (mitochondrial) | 56 | 2 |
| Carnitine shuttle (peroxisomal) | 4 | 1 |
| Drug metabolism | 386 | 317 |
| Exchange/demand reactions | 1890 | 1890 |
| Fatty acid oxidation | 117 | 60 |
| Glycerophospholipid metabolism | 2 | 2 |
| Miscellaneous | 18 | 18 |
| N-glycan metabolism | 9 | 9 |
| Protein assembly | 1 | 1 |
| Sphingolipid metabolism | 1 | 1 |
| Transport reactions | 4199 | 1862 |
| Xenobiotics metabolism | 2 | 2 |

<!--
with Q1 (st, c) as (
	select subsystem_str, count(*) from reaction where is_transport is true group by subsystem_str
),  Q2 (st, c) as (
	select subsystem_str, count(*) from reaction where is_transport is true and
	reaction.id not in (select reaction_id from reaction_modifier) group by subsystem_str
)
select Q1.st, Q1.c, Q2.c from Q1, Q2 where Q1.st = Q2.st order by Q1.st
-->

#### Split cytosol:

The scripts that help with the groups making can be find [here](https://github.com/SysBioChalmers/HMA_Sandbox/blob/master/Pierre/JavaMapTools/CytosolSplit.java) and [here](https://github.com/SysBioChalmers/HMA_Sandbox/blob/master/Pierre/JavaMapTools/SubsystemMapStat.java).
