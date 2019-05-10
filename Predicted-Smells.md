Software systems often exhibit design problems, which can be introduced either during development or along their evolution. These problems have a negative impact on the quality of the system and make maintenance difficult, as they degrade its design structure. Architectural smells (AS) can be defined as a combination of architectural constructs that often indicate modifiability problems in the system. An AS usually comes from a poorly understood or sub-optimal design decision. Different architectural smells have been catalogued in the literature. Of particular relevance to this tool are the so-called dependency-based smells, which involve interactions among system elements. These smells occur when one or more elements violate design principles or rules, which often manifest themselves as undesired dependencies in the module structure.
This tool focuses on three types of smells:
* Cyclic Dependency.
* Hub-like Dependency.
* Unstable Dependency.

Although the smells above apply to both classes and packages, the tool only focuses on packages. This choice stems from the fact that the package structure of a system provides an approximate view of the architectural modules, which often reflects the decomposition criteria followed by the developers of the system.

## Cyclic Dependency
In this smell, various elements directly or indirectly depend on each other to function properly. For example, the Figure depicts a cycle among four packages in Apache Derby, which appeared in version 10.2.1.16. The packages are connected by means of usage relations (dependencies). In general, the chain of relations among packages breaks the desirable acyclic nature of a sub-system's dependency structure. Thus, the elements involved in a cycle can be hard to maintain, test or reuse in isolation. Cycles might have different shapes, and some cycles might be more harmful for the system health than others might. The typical strategies for detecting cycles in the package structure are based on the DFS algorithm for graphs.

<img src="https://github.com/tommantonela/ASPredictor/blob/gh-pages/derby_example_cycle_1.png" width="307" height="345">

[Click](https://github.com/tommantonela/ASPredictor/blob/gh-pages/derby_example_cycle_1.png) to see the image in full size.

## Hub-like Dependency
This smell arises when an element has outgoing and incoming dependencies with a large number of other components.
For example, the Figure shows that package org.apache.derby.catalog.types uses 7 packages and is used by 5 other packages in version 10.11.1.1, which altogether transform the package into a hub. The strategy for detecting potential hubs in a package network first computes the median of the number of incoming and outgoing dependencies of all packages. Then, for each package, it checks if both its incoming and outgoing dependencies are greater than the incoming and outgoing medians respectively, and finally checks whether the difference between incoming and outgoing dependencies is less than a fraction of the total dependencies of that package.

<img src="https://github.com/tommantonela/ASPredictor/blob/gh-pages/derby_example_hub_1.png" width="562" height="470">

[Click](https://github.com/tommantonela/ASPredictor/blob/gh-pages/derby_example_hub_1.png) to see the image in full size.

## Unstable Dependency
This smell refers to an element that depends on other elements that are less stable than it is. Elements affected by this smell might cause a ripple effect of changes in the system. In this sense, this type of smell is sensible to changes in the global structure of the system. For example, the Figure shows that org.apache.derby.mbeans becomes unstable in version 10.10.1.0, due to changes in its dependencies, which consequently alter its Instability score. As a result, the package ends up depending on two packages (org.apache.derby.iapi.services.monitor and org.apache.iapi.monitor) with a lower Instability score. The strategy for detecting unstable elements relies on the computation of the Instability metric1. Note that the metric was originally defined for classes, in which dependencies simply involve two classes. When extending this definition to packages, we need to distinguish between: i) packages coupled due to only one class in each package being dependent on each other, and ii) packages coupled due to dependencies with multiple class. In this regard, the definition is extended to contemplate the weight of the dependencies and not solely their number. Then, once the metric is computed, a package is deemed unstable it is afferent of another less stable package. The more dependencies a package (affected by the smell) has with other unstable packages, the stronger the smell is.

<img src="https://github.com/tommantonela/ASPredictor/blob/gh-pages/derby_example_unstable_1.png" width="538" height="402">

[Click](https://github.com/tommantonela/ASPredictor/blob/gh-pages/derby_example_unstable_1.png) to see the image in full size.
