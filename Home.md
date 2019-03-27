Welcome to the ASPredictor wiki! ASPredictor is a tool for predicting dependency-based Architectural Smells and also the evaluation of those predictions using a sequence of system versions.

# Features

* Machine Learning-based dependency prediction.
* Three types of architectural smell prediction (cyclic dependency, hub-like dependency, unstable dependency).
* Dependency graph extraction.
* Topological metrics from dependency graphs.
* Content-based similarity analysis of dependency graphs.
* Evaluation of predictions 

# Pipeline Description

The main functionality consists of three steps, namely: pre-processing, classification construction, and smell prediction.

![Tool Pipeline Overview](https://github.com/tommantonela/ASPredictor/blob/gh-pages/tool_pipeline.png)

[Click](https://github.com/tommantonela/ASPredictor/blob/gh-pages/tool_pipeline.png) to see the image in full size.

- The _Extract-Detect_ component parses Java source code from predefined versions and extracts information about packages and their usage relations (with other packages) in the form of dependency graphs. This extraction relies on a Java static analyzer. The package dependency graphs are stored in Rigi format.

- The _Dep-Pred_ component is responsible for building a binary classifier for individual dependencies. This component takes two dependency graphs as inputs, and produces an ordered list of predicted dependencies. The predicted dependencies and their probability of appearance are stored in XML format. The classifier can be configured with different types of features and parameters. 

- The _Smell-Pred_ component receives the corresponding dependency graphs and the information of the predicted dependencies, and identifies potentially ”new” AS in the expanded graph to appear in the next system version. These ”new” smells are reported to the engineer as a ranking. Smells are ranked according to a confidence score, which is based on the characteristics of the new smells and the relevance of the dependencies forming them. The relevance of the dependencies can be adjusted by means of reinforcement learning mechanism.

At last, the results of the predictions, both at the level of individual dependencies or smells, can be evaluated with the _Eval_ component. This component takes as input a test version, i.e., system version for which predictions were made). For this retrospective evaluation, Eval compares the predicted dependencies and/or smells with the actual dependencies/smells, and computes typical Machine Learning metrics such as: precision, recall, F-measure and nDCG.

# Documentation

The components also allow several configuration options.

```
 -classifier <arg>     The base classifier to be used for predictions.
                       Currently only smo, j48, kstar, ibk, bayes, smo-rbf
                       are supported.If the option is not present the
                       default smo is selected.
 -dependencies         Predicts the dependencies between the two specified
                       versions
 -evaluate <arg>       Evaluates the specified predictions: dependency,
                       cycle, hub, unstable. Requires to specify a third
                       version to which compare the predictions.
 -fs <arg>             In case feature selection is to be applied in the
                       prediction task. It can take to parameters: the
                       name of the technique (currently only infogain and
                       gainratio are supported), and the percentage of
                       features to select. If no parameters are specified,
                       the default information gain retaining the 75% of
                       original features is applied.
 -help                 Prints this message
 -output_path <arg>    Path where to store the output. In case it is not
                       present it creates a directory in the input path
 -parse                Parses the system versions in the path specified
                       and computes the corresponding similarities. System
                       version can be .zip, .tar, .tar.gz, .jar or a plain
                       directory.
 -path <arg>           Directory with the system versions
 -reinforcement        Uses reinforcement for the prediction (i.e.
                       considers the history of predictions for the
                       current one).
 -similarities <arg>   File with the list of similarities to use in the
                       prediction. If the option is not present, the
                       default set of similarities is used.
 -similarity <arg>     File with the list of similarities to use in the
                       prediction. If the option is not present, the
                       default set of similarities is used.
 -smell <arg>          Predicts the specified type of smell and stores the
                       output. Three smells are supported: cycles, hubs,
                       unstable
 -versions <arg>       The two versions to analyse
```

# License

_ASPredictor_ is licenced under the Apache License V2.0. Copyright 2016 - ISISTAN - UNICEN - CONICET

# Additional Information

For more information check: 
* _Can network analysis techniques help to predict design dependencies? An Initial Study_ J. Andrés Díaz-Pace, Antonela Tommasel, Daniela Godoy. 2018 IEEE International Conference on Software Architecture Companion (ICSA-C) [10.1109/ICSA-C.2018.00025](https://arxiv.org/pdf/1808.02776.pdf)

* _Towards Anticipation of Architectural Smells using Link Prediction Techniques_ J. Andrés Díaz-Pace, Antonela Tommasel, Daniela Godoy. 2018 IEEE 18th International Working Conference on Source Code Analysis and Manipulation (SCAM) [10.1109/SCAM.2018.00015](https://arxiv.org/pdf/1808.06362.pdf)