# GBS4EO Blog

To be continued...

<!-- ## Two new GBS4EO papers headed to IGARSS 2027

Can a photonic quantum computer help us make sense of what satellites see? That’s the question behind GBS4EO, and today we’re sharing two new results from the project: a quantum-native method for choosing the most useful spectral bands in hyperspectral images, and a quantum-native approach to finding methane plumes in airborne imagery. We’re preparing both papers for submission to IGARSS 2027, the IEEE International Geoscience and Remote Sensing Symposium.

## About GBS4EO

GBS4EO (Gaussian Boson Sampling for Earth Observation) is a project in ESA Φ-lab’s Collaborative Innovation Network. It asks whether Gaussian Boson Sampling (GBS), a model of photonic quantum computing, can be useful for analyzing Earth Observation data. KP Labs leads the project as prime contractor, working with IT4Innovations National Supercomputing Center (Czech Republic) and Jagiellonian University (Poland).

The project links quantum machine learning to two concrete Earth Observation tasks: hyperspectral band selection and methane leak detection. The idea that ties the work together is to recast both tasks as graph problems that a GBS device can sample. Spectral bands or pixels become the nodes of a graph, and GBS is used to find densely connected groups of nodes. Those groups are then turned into selected features or segmentation labels.

Along the way, the team has built AI-ready datasets and classical baselines, the open-source Quantula library of Earth Observation algorithms, and a GBS Compiler that translates photonic operations into qubit-based circuits exportable as OpenQASM 2.0. Both repositories are public on GitHub.

## Why Gaussian Boson Sampling?

In a GBS device, squeezed light passes through a network of beam splitters and phase shifters, and detectors count the photons that come out of each mode. The probability of each detection pattern depends on a matrix function called the hafnian. If the matrix is the adjacency matrix of a graph, the hafnian counts the graph’s perfect matchings.

Dense subgraphs have many perfect matchings. So if you encode a graph into a GBS device, its samples naturally point towards the graph’s densest regions. That makes GBS a kind of probabilistic “dense-subgraph finder”, and many data-analysis problems can be phrased as finding tightly connected groups. Both of our new papers build on this idea.

## Paper 1: Gaussian Boson Sampling for feature selection

Hyperspectral sensors record hundreds of narrow spectral bands, and many of them carry nearly the same information. Choosing a small, informative subset of bands makes downstream models faster and often more accurate.

In our approach, each spectral band is a node in a graph. Two bands are connected when they are similar enough. GBS then samples clusters of mutually redundant bands, and from each cluster we keep one representative band (chosen using mutual information). A key ingredient is how “similarity” is defined. Alongside standard distances, we introduce a combined metric that mixes a statistical measure (variation of information) with a measure of local spatial structure (comparing how texture and edges vary across each band). As far as we know, accounting for both statistical and spatial redundancy in this way is new for GBS-based clustering.

We plugged the method into the CANNIBAL semantic segmentation pipeline and tested it on the well-known Pavia University hyperspectral dataset. To keep the problem small enough for exact simulation, the 103 original bands were first compressed to 12 principal components. All experiments ran on Piquasso, a state-of-the-art GBS simulator, with a 100-tree random forest as the classifier.

The preliminary results are encouraging:
- GBS-based selection gave weighted F1 scores comparable with established classical methods (mutual-information selection, first-k principal components, CANNIBAL and BOMBS) across the band budgets tested.
- In some settings it outperformed CANNIBAL and BOMBS, and it beat random band selection for most budgets while being much more stable.
- The analysis also showed where to improve. GBS tends to rediscover the variance ordering of the components, and for larger band budgets it sometimes groups two informative components together and drops one. Further tuning should address this.

Because it’s a self-contained selection step, the algorithm can be dropped into any machine-learning pipeline that includes feature selection, including larger hybrid quantum–classical workflows.

## Paper 2: Gaussian Boson Sampling for pattern recognition – detecting methane

Methane is a powerful greenhouse gas, and spotting leaks from above is one of the most valuable things Earth Observation can do. Our second paper turns GBS into a semantic segmentation tool and applies it to methane plume detection.

Here each pixel is a node. In every iteration, the algorithm samples a handful of labeled “anchor” pixels from the training data (some with methane, some background) together with a group of nearby unlabeled pixels from the image being analyzed. It builds a graph linking pixels with similar spectra and uses GBS to find dense clusters. When an unlabeled pixel lands in a cluster with labeled anchors, it collects “votes” for methane or background. After many iterations, each pixel takes the label with the most evidence.

Each pixel is described by eight selected AVIRIS bands plus the MAG1C methane-enhancement product. MAG1C helps both to measure similarity and to pick strong methane examples as anchors. It never sets the labels themselves, which come only from the training annotations. Because exact GBS simulation is costly, we evaluated the method on 100 representative crops from the STARCOP dataset, each containing both a methane plume and background.

Averaged over the 100 crops, the method detected methane plumes with useful accuracy and recovered most of the methane-bearing pixels. Because background dominates every scene, recall and F1 matter more here than raw accuracy.

Performance varied from scene to scene. In favorable scenes, the predicted plumes closely matched the ground truth, while harder scenes left more room for improvement.

Most pixels received at least one vote during sampling. The main remaining gap comes from pixels the sampler never visited, which gives us a clear next step: smarter sampling that favors unvisited pixels, and a nearest-neighbor step to label leftovers and clean up the final map.

## See you at IGARSS 2027

We’re preparing both papers for submission to IGARSS 2027, the flagship symposium of the IEEE Geoscience and Remote Sensing Society. It takes place in Reykjavík, Iceland, on 11–16 July 2027, under the theme Global Vision for a Changing Planet. If you’re working at the crossroads of quantum computing and remote sensing, we’d love to talk. Get in touch, or look out for us in Reykjavík.

## Acknowledgments

This work was carried out within the GBS4EO project, developed under ESA Contract No. 4000147776/25/I-DT-bgh. -->
