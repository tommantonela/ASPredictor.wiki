The tables below list the characteristics of the 5 systems for the ranges of versions analyzed in this study. The table features the structural changes between pairs of versions in terms of  added, removed and maintained packages and edges. As it can be observed, for most systems (with the exception of the first Ant versions), the package structure remains relatively stable. Moreover, in all pairs of consecutive versions (with the exception of the last Derby version) edges between already existing packages were added, which gives good chances of predicting those edges. 

The tables also report the number of ASs detected for each version. The problem of finding cycles in a graph is NP. In this sense, finding all cycles in a system might be time-consuming for systems having a high number of packages and edges connecting them, such as Hibernate. In this context, the size of the cycles to consider was limited to a maximum of ``10`` and a minimum of ``3``. Due to the high number of packages in Hibernate, its maximum cycle size was set to ``6``. The reported cycles include every possible cycle in the system, disregarding whether the cycles include edges in-between sub-packages, which accounts for the high number of discovered cycles.

For each version, we also report the number of predictable smells. Note that the total number of _"new"_ smells might not match the number of predictable smells, as not every new smell might be predictable. In the case of CD smells, the number of dependencies needed to close those predictable smells is also reported, which is lower than the number of predictable cycles. Cycle predictability was assessed considering that every package in the cycle was already present in the system, and at least one of the involved dependencies does not currently exist. On the other hand, in the case of HLD and UD smells, it was only checked whether the package affected by the smell was already present in the system. Given that this is a global phenomenon, it might occur that although a package already exists, it might need dependencies with other unknown packages in order to become an HLD or UD instance. As another observation, we should mention that not every pair of versions in the selected evolution path is useful for predictions, given that there might not be smells to predict for every pair of them. 

### Apache Ant
![Apache Ant](https://github.com/tommantonela/ASPredictor/blob/gh-pages/table_ant.png)

### Apache Camel
![Apache Camel](https://github.com/tommantonela/ASPredictor/blob/gh-pages/table_camel.png)

### Apache Cxf
![Apache Cxf](https://github.com/tommantonela/ASPredictor/blob/gh-pages/table_cxf.png)

### Apache Derby
![Apache Derby](https://github.com/tommantonela/ASPredictor/blob/gh-pages/table_derby.png)

### Hibernate
![Hibernate](https://github.com/tommantonela/ASPredictor/blob/gh-pages/table_hibernate.png)

### Weka
![Weka](https://github.com/tommantonela/ASPredictor/blob/gh-pages/table_weka_.png)