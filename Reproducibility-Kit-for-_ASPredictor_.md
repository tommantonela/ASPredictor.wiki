This page provides a guide for reproducing the results in the paper "A Dependency-based Prediction Approach for Architectural Smells".

## Required Files

We will be using the files in the `reproducibility-kit` folder.

```
reproducibility-kit/
├── apache-ant.zip
├── apache-derby.zip
├── ASPredictor-developer.jar
├── evaluation-paths.txt
├── similarity-names.txt
```

Due to size restrictions, some files could not be pushed to the repository. In the following links, you can download the corresponding files:
* [Apache Camel](https://drive.google.com/file/d/1qyCflQ9DFoSpUcc6TotW-8L8uNV7djr2/view?usp=sharing)
* [Apache Cxf](https://drive.google.com/file/d/1sJ1F_RuAVSa-iQbWQLHEQkxtNYpoZKJF/view?usp=sharing)
* [Hibernate](https://drive.google.com/file/d/1yxyUod2XjjK5fADJDNFZo9NjAIJiTDaI/view?usp=sharing)

Each of the `.zip` files contains the `.odem` and `similarity` files required for running and evaluating the predictions. For example, `hibernate.zip` contains:
```
hibernate/
├── hibernate-core-5.0.0.Final.odem
├── hibernate-core-5.0.0.Final.zip-similarities-lexical-null-package.txt
├── hibernate-core-5.1.0.Final.odem
├── hibernate-core-5.1.0.Final.zip-similarities-lexical-null-package.txt
├── hibernate-core-5.2.0.Final.odem
├── hibernate-core-5.2.0.Final.zip-similarities-lexical-null-package.txt
├── hibernate-core-5.3.0.Final.odem
├── hibernate-core-5.3.0.Final.zip-similarities-lexical-null-package.txt
├── hibernate-core-5.4.0.Final.odem
├── hibernate-core-5.4.0.Final.zip-similarities-lexical-null-package.txt
```

 `ASPrediction-developer.jar` is a version of the ASPredictor tool that support the full evaluation of all alternatives proposed in the paper. In this context, the main difference with ASPredictor is that it allows to run and evaluate the predictions over the full selected evolution paths. `similarity-names.txt` allows to define the similarities to be considered in the evaluation. By default, the file contains all the similarities that can be used. To unselect a similarity, remove it from the file or comment the line by using `#`. Finally, `evaluation-paths.txt` contains the names of the considered versions for each system and the links to such versions in the corresponding repositories.

## Parametrisation Options

`AsPredictor-developer` requires two parameters:
* `prediction-type`. Which smell prediction to run and evaluate. Several alternatives are possible, the ones corresponding to the ones presented and evaluated in this paper are:
  * `cycle`. Adds all dependencies predicted in the first phase of the approach to the existing dependency graph and then searches the expanded graph for new cycles involving any of this new dependencies.
  * `hub-node-edges`. Considers all dependencies predicted in the first phase referring to a node altogether, i.e. considers the possibility in which a package needs to be added multiple dependencies for becoming a hub.
  * `unstable`. Adds all dependencies predicted in the first phase to the existing dependency graphs and then searches the expanded graphs for packages incidental to the newly added dependencies that fit the definition of unstable dependency.
  * `cycle-timeseries`, `hub-timeseries`, `unstable-timeseries`. Add to the corresponding smell filtering alternatives the feedback phase based on reinforcement learning.

* `paths`. A sequence of one or more paths of the directories to analyse. Each directory must contain all the files necessary for running the evaluation. There is no need to indicate the range of versions to include in the evaluation, as all versions in the directory will be considered in the evaluation.

For a description of the other available alternatives, refer to our previous paper ["Towards Anticipation of Architectural Smells using Link Prediction Techniques"](https://arxiv.org/pdf/1808.06362.pdf).

## Running Example

Running `ASPredictor-developer` without any parameters prints the possible parameterisations.
```
$ java -jar ASPredictor-developer.jar 
$ 0 --> cycle, cycle-ind, hub-ind, hub-node-edges, hub-edges, hub-feedback, cycle-feedback,unstable, unstable-feedback
$ 1 --> The directory paths to analyse.
```

Let's consider a sub-set of the Apache Camel files, including three versions:
```
apache-camel/
├── apache-camel-2.0.0.odem
├── apache-camel-2.0.0-src.zip-similarities-lexical-null-package.txt
├── apache-camel-2.1.0.odem
├── apache-camel-2.1.0-src.zip-similarities-lexical-null-package.txt
├── apache-camel-2.2.0.odem
├── apache-camel-2.2.0-src.zip-similarities-lexical-null-package.txt
```
We want to predict hubs and evaluate them, hence, we are going to run `ASPredictor-developer` with the following parameters:

```
$ java -jar ASPredictor-developer.jar hubs ./apache-camel
```

Note that the file `similarity-names.txt` should be in the same folder as `ASPredictor-developer.jar`. 
This execution will print some information in the standard output:

```
$ [apache-camel-2.0.0, apache-camel-2.1.0, apache-camel-2.2.0]
$ apache-camel-2.0.0 ## apache-camel-2.1.0 ## apache-camel-2.2.0 Wed Aug 07 16:08:04 ART 2019
$ ALL FINISHED! Wed Aug 07 16:08:09 ART 2019
```
* `[apache-camel-2.0.0, apache-camel-2.1.0, apache-camel-2.2.0]`. The list of versions to analyse.
* `apache-camel-2.0.0 ## apache-camel-2.1.0 ## apache-camel-2.2.0 Wed Aug 07 16:08:04 ART 2019`. The span of versions being analysed. 
* `ALL FINISHED! Wed Aug 07 16:08:09 ART 2019`. The finishing time of the execution.

### Generated Output

Running the evaluation generates two ouptup files:
* `SMELL-PREDICTION-evaluated_directory-prediction_type.txt`. Summarises for each set of three versions the evaluation metrics including precision, recall, F-Measure, specificity, sensitivity, true positives, false negatives, false positives and true negatives.
* `SMELL-PREDICTION-AUX-evaluated_directory-prediction_type.txt`. Includes additional information of the execution. For example: the similarities used in the prediction, the confusion matrix of the dependency prediction phase, the number of predictable smells, and the confusion matrix of the smell prediction phase. In the case of a feedback prediction is performed, the output also includes: the number of smells to predict and the ranking of smells.


Where:
* `evaluated_directory` represents the evaluated directory (second parameter).
* `prediction_type` represents the name of class that implemented the evaluated strategy (first parameter).

#### Example Output 
In the case of the command run in the previous section, the two generated files are:
* `SMELL-PREDICTION-apache-camel-package-hub_prediction.HubPredictionAllEdgesNode.txt`.
```
apache-camel-2.0.0 ## apache-camel-2.1.0 ## apache-camel-2.2.0
Precision;Recall;smile.validation.FMeasure@7e2d773b;Specificity;Sensitivity;TP;FN;FP;TN;
 yes;0.1111111111111111;1.0;0.19999999999999998;0.8367346938775511;1.0;1;0;8;41;
 no;1.0;0.8367346938775511;0.9111111111111111;1.0;0.8367346938775511;41;8;0;1;
 avg;0.5555555555555556;0.9183673469387755;0.5555555555555556;0.9183673469387755;0.9183673469387755;
```

* `SMELL-PREDICTION-AUX-apache-camel-package-hub_prediction.HubPredictionAllEdgesNode.txt`.
```
[apache-camel-2.0.0, apache-camel-2.1.0, apache-camel-2.2.0]
apache-camel-2.0.0 ## apache-camel-2.1.0 ## apache-camel-2.2.0
outputScores
apache-camel-2.1.0 _#_ apache-camel-2.2.0 :: [org.apache.camel]
[fields-methods-calls#Cosine, variables#Cosine, fields-variables-methods#Cosine, fields#Cosine, fields-variables-methods-calls#Cosine, methods#Cosine, imports-fields-methods-variables#Cosine, imports#Cosine, comments#Cosine, imports-fields-methods-variables-comments#Cosine, fields-methods#Cosine, imports-fields-methods-variables-comments-calls#Cosine, imports-fields-methods-variables-calls#Cosine, fields-variables#Cosine, calls#Cosine, methods-calls#Cosine]
comments#Cosine
PAQUETES -- 48
[fields-methods-calls#Cosine, variables#Cosine, fields-variables-methods#Cosine, fields#Cosine, fields-variables-methods-calls#Cosine, methods#Cosine, imports-fields-methods-variables#Cosine, imports#Cosine, comments#Cosine, imports-fields-methods-variables-comments#Cosine, fields-methods#Cosine, imports-fields-methods-variables-comments-calls#Cosine, imports-fields-methods-variables-calls#Cosine, fields-variables#Cosine, calls#Cosine, methods-calls#Cosine]
comments#Cosine
[fields-methods-calls#Cosine, variables#Cosine, fields-variables-methods#Cosine, fields#Cosine, fields-variables-methods-calls#Cosine, methods#Cosine, imports-fields-methods-variables#Cosine, imports#Cosine, comments#Cosine, imports-fields-methods-variables-comments#Cosine, fields-methods#Cosine, imports-fields-methods-variables-comments-calls#Cosine, imports-fields-methods-variables-calls#Cosine, fields-variables#Cosine, calls#Cosine, methods-calls#Cosine]
comments#Cosine
=== Confusion Matrix ===

    a    b   <-- classified as
   11    0 |    a = true
   37 2167 |    b = false

48 --- [org.apache.camel.builder.xml-org.apache.camel.model, org.apache.camel.component.seda-org.apache.camel.component.vm, org.apache.camel.processor-org.apache.camel.component.bean, org.apache.camel.component.seda-org.apache.camel.model, org.apache.camel.component.seda-org.apache.camel.builder, org.apache.camel.processor.interceptor-org.apache.camel.management, org.apache.camel.builder-org.apache.camel.management.event, org.apache.camel.impl-org.apache.camel.processor.aggregate, org.apache.camel-org.apache.camel.util, org.apache.camel.processor.idempotent-org.apache.camel.model, org.apache.camel.component.dataset-org.apache.camel.builder, org.apache.camel.converter.jaxp-org.apache.camel.converter, org.apache.camel.component.file-org.apache.camel.builder, org.apache.camel.util-org.apache.camel.builder, org.apache.camel.model-org.apache.camel.processor.exceptionpolicy, org.apache.camel.impl.converter-org.apache.camel.builder, org.apache.camel.impl-org.apache.camel.component.file, org.apache.camel.builder.xml-org.apache.camel.builder, org.apache.camel.processor.interceptor-org.apache.camel.builder, org.apache.camel.builder-org.apache.camel.component.bean, org.apache.camel.builder-org.apache.camel.management, org.apache.camel.view-org.apache.camel.spi, org.apache.camel.converter.jaxp-org.apache.camel.converter.stream, org.apache.camel.spi-org.apache.camel.util, org.apache.camel.view-org.apache.camel.impl, org.apache.camel.component.seda-org.apache.camel.processor.aggregate, org.apache.camel.impl.converter-org.apache.camel.impl, org.apache.camel.converter-org.apache.camel.converter.jaxp, org.apache.camel.processor.idempotent-org.apache.camel.component.file, org.apache.camel-org.apache.camel.impl, org.apache.camel.component.file-org.apache.camel.component.file.strategy, org.apache.camel.component.bean-org.apache.camel.model, org.apache.camel.processor.exceptionpolicy-org.apache.camel.builder, org.apache.camel.model.dataformat-org.apache.camel.builder, org.apache.camel.component.bean-org.apache.camel.processor.aggregate, org.apache.camel.component.dataset-org.apache.camel.model, org.apache.camel.component.mock-org.apache.camel.component.dataset, org.apache.camel.component.dataset-org.apache.camel.spi, org.apache.camel.component.mock-org.apache.camel.model, org.apache.camel.component.seda-org.apache.camel.processor, org.apache.camel.model.language-org.apache.camel.model, org.apache.camel.processor.loadbalancer-org.apache.camel.model, org.apache.camel.processor.resequencer-org.apache.camel.model.config, org.apache.camel.processor.loadbalancer-org.apache.camel.component.browse, org.apache.camel.processor-org.apache.camel.builder, org.apache.camel.builder-org.apache.camel.component.mock, org.apache.camel.converter.jaxp-org.apache.camel.view, org.apache.camel.builder-org.apache.camel.util.concurrent]
Classification Time;5646
[NEW PROBLEMATICS] :: [org.apache.camel]
Filtering Time;45
50 50
ROW=truth and COL=predicted
class  0 |      41 |       8 |
class  1 |       0 |       1 |
Precision;Recall;smile.validation.FMeasure@7e2d773b;Specificity;Sensitivity;TP;FN;FP;TN;
 yes;0.1111111111111111;1.0;0.19999999999999998;0.8367346938775511;1.0;1;0;8;41;
 no;1.0;0.8367346938775511;0.9111111111111111;1.0;0.8367346938775511;41;8;0;1;
 avg;0.5555555555555556;0.9183673469387755;0.5555555555555556;0.9183673469387755;0.9183673469387755;
```
