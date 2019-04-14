In the `example` folder you can find three system versions for testing the predictor: `apache-camel-2.0.0`, `apache-camel-2.1.0` and `apache-camel-2.2.0`. For both `apache-camel-2.0.0` and `apache-camel-2.1.0`, the folder contains:

* Source code for extracting the dependency graph and computing the dependencies.
* `.odem` file from which the dependency graph can also be extracted.

* `VERSION_NAME_contains.rsf` file containing the extracted class-package structure. This file is the result of using the `parse` option. 
* `VERSION_NAME_similarities.rsf` file containing the computed similarities (either topological, content-based or both types of similarities). This file is the result of using the `parse` option.
* `VERSION_NAME_depends.rsf` file contaning the dependencies in the system. This file is the result of using the `parse` option.

* `VERSION_NAME_PREVIOUS-VERSION_NAME-CURRENT_predicted_dependencies_CLASSIFIER.odem` file containing the predicted dependencies and their confidence score. `VERSION_NAME_PREVIOUS` and `VERSION_NAME_CURRENT` are the versions on which the prediction is based on, and `CLASSIFIER` is the name of the classifier used in the prediction.This file is the result of using the `dependencies` option.



## Format of `contains.rsf`

Each line in the file represents the class-package structure of the system and has three elements:
`contains package class`
where: 
* `contains` defines the relationship between the the `class` and `package` elements.
* `package` the package containing `class`.
* `class` the class in `package`.

Example of a fragment of the class-package structure of version `apache-camel-2.0.0`:
```
contains org.apache.camel.component.file org.apache.camel.component.file.GenericFileBinding
contains org.apache.camel.language.simple org.apache.camel.language.simple.SimpleLanguage
contains org.apache.camel.processor.exceptionpolicy org.apache.camel.processor.exceptionpolicy.ExceptionPolicyStrategy
contains org.apache.camel.component.dataset org.apache.camel.component.dataset.DataSetSupport
contains org.apache.camel.model org.apache.camel.model.DescriptionDefinition
contains org.apache.camel.processor.resequencer org.apache.camel.processor.resequencer.ExpressionResultComparator
contains org.apache.camel.impl org.apache.camel.impl.DefaultLanguageResolver
contains org.apache.camel.model org.apache.camel.model.Constants
```

## Format of `depends.rsf`

Each line in the file represents an existing dependeny in the graph and contains three elements: 
`dependency (packages) strength`
where:
* `dependency` defines the type of relationship between `packages` and `strength`
* '(packages)' has three elements: 'depends', `PACKAGE_SOURCE` and `PACKAGE_TARGET` where
    *  `depends` represents the type of relationship between `PACKAGE_SOURCE` and `PACKAGE_TARGET`.
    *  `PACKAGE_SOURCE` the package that depends on `PACKAGE_TARGET`.
    *  `PACKAGE_TARGET` the package on which `PACKAGE_SOURCE` depends on.
* `strength` defines the strength or weight of the dependency, based on the number of dependencies between the classes in the corresponding packages (i.e. how many classes on `PACKAGE_SOURCE` depended on classes in `PACKAGE_TARGET`).

Example of a fragment of the dependency graph of version `apache-camel-2.0.0`:
```
dependency "("depends",org.apache.camel.component.bean","org.apache.camel.builder")" 2.0
dependency "("depends",org.apache.camel.component.bean","org.apache.camel")" 73.0
dependency "("depends",org.apache.camel.component.bean","org.apache.camel.processor")" 1.0
dependency "("depends",org.apache.camel.component.bean","org.apache.camel.impl")" 5.0
dependency "("depends",org.apache.camel.component.bean","org.apache.camel.spi")" 5.0
dependency "("depends",org.apache.camel.component.bean","org.apache.camel.builder.xml")" 1.0
dependency "("depends",org.apache.camel.component.bean","org.apache.camel.util")" 13.0
dependency "("depends",org.apache.camel.component.bean","org.apache.camel.language")" 5.0
```

## Format of `similarities.rsf`

Each line represents the similarity between two packages in the dependency graph and contains three elements:
`similarity (dependency) score`
where:
* `similarity` represents the name of the computed similarity.
* `(dependency)` represents the dependency (i.e. the pair of packages) for which the similarity is being computed.
* `score` defines the similarity score between the packages in `(dependency)`

Example of a fragment of the package similarities for version `apache-camel-2.0.0`:
```
fields-methods-calls#Cosine "("dependency",org.apache.camel.component.bean","org.apache.camel.model.dataformat")" 0.4980476
fields-methods-calls#Cosine "("dependency",org.apache.camel.component.bean","org.apache.camel.language.simple")" 0.46760795
fields-methods-calls#Cosine "("dependency",org.apache.camel.component.bean","org.apache.camel.processor.interceptor")" 0.67660904
fields-methods-calls#Cosine "("dependency",org.apache.camel.component.bean","org.apache.camel.util.concurrent")" 0.33200333
adamicadar "("dependency",org.apache.camel.builder.xml","org.apache.camel.component.vm")" 0.2675464
adamicadar "("dependency",org.apache.camel.builder.xml","org.apache.camel.processor.loadbalancer")" 0.5560854
adamicadar "("dependency",org.apache.camel.builder.xml","org.apache.camel.model.language")" 1.1906006
adamicadar "("dependency",org.apache.camel.builder.xml","org.apache.camel.language")" 0.4342945
```

## Format of `predicted_dependencies_CLASSIFIER.xml`

The `.xml` contains a root element `<dependencies>`, which comprises '<dependency>' nodes. In the definition of the root element are included the similarities that were used in the prediction task. Each `<dependency>` node is defined as follows:

```
<dependency>
	<source> PACKAGE <\source>
	<target> PACKAGE ON WHICH SOURCE DEPENDS ON </target>
	<confidence> THE CONFIDENCE OF THE PREDICTION </confidence>
<\dependency>
```

Example of a fragment of the predicted dependencies for version apache-camel-2.2.0` based on the information provided by versions `apache-camel-2.0.0` and apache-camel-2.1.0`:
```
<dependencies>comments#Cosine, imports#Cosine, methods#Cosine, variables#Cosine, fields#Cosine, calls#Cosine, imports-fields-methods-variables-comments#Cosine, imports-fields-methods-variables#Cosine, fields-variables-methods#Cosine, fields-methods#Cosine, fields-variables#Cosine, imports-fields-methods-variables-comments-calls#Cosine, imports-fields-methods-variables-calls#Cosine, fields-variables-methods-calls#Cosine, fields-methods-calls#Cosine, methods-calls#Cosine, commonneighbours, commonfollowees, commonfollowers, sorensen, adamicadar, katz, russellrao, resourceallocation, relativematching<features/>
	<dependency>
		<source>org.apache.camel.spi</source>
		<target>org.apache.camel.impl</target>
		<confidence>0.99989855</confidence><
	/dependency>
	<dependency>
		<source>org.apache.camel.util</source>
		<target>org.apache.camel.component.mock</target>
		<confidence>0.6334137</confidence>
	</dependency>
...
<\dependencies>
```